# Security audit of Mobius (DRAFT)

## Way of thinking

- We can try to reason using different scales and different assumptions
- Measure the security at the Ring level (the ring size is the size of the anonymity set)
- Consider Mobius as a whole and measure the security of the entire system (the anonimity set is the sum of the sizes of all the rings. All rings are included/taken into consideration)

## Does an attack similar to CoinJoin Sudoku apply to Mobius ?
See: http://www.coinjoinsudoku.com for the description of the attack

### Initial idea behind CoinJoin: Exchange of the EXACT same funds
(See: Bitcoin client SX)

All users could only use the CoinJoin feature when they are willing to each contribute and receive the **exact same amount** of funds.

### Relaxed version of CoinJoin

Because the original approach does not permit for change addresses, all participants must have equivalent balances in their input addresses before participating in CoinJoin.
This is not convenient in practice. As most people will not be interested in the same denominations of transfer, this would introduce a lot of latency in the system.
In order to make the model more acceptable for wide use, Gregory Maxwell proposed a solution that is more flexible than the initial CoinJoin. Now, all *N* users would **agree** on a **uniform output** size and provide **inputs** amounting to **at least that size**.
In such a scenario, the transaction would have *N* outputs of that size (the size the users agreed on), and potentially *N* or more outputs (*N* outputs, plus some additional change outputs), if some users provided input in excess of the target.

### SharedCoin solution

The problem with Gregory Maxwell's solution is that users would still need to have an interest in receiving the same output. While, the condition on the inputs has been relaxed, the system remains quite not flexible with such an assumption. Making this solution not really applicable for wide use (as the system would still have too much latency).

In order to fix the aforementioned problem, 'Blockchain.info' implemented their own mixing service: SharedCoin.
In SharedCoin, transactions have drastically different numbers of inputs and outputs. This means that there are either many change addresses that are included as outputs, *OR*, that SharedCoin attempts to obscure the path of customer funds by splitting and joining them into a random number of addresses.

While this online mixing tool seemed robust, Kristov Atlas showed in his [article](http://www.coinjoinsudoku.com/advisory/) that this system was flawed.
The CoinJoin Sudoku attack tries to identify individual participants in a SharedCoin transaction by searching for common ownership of inputs and outputs. This attack allows an attacker to know whether a set pf input addresses and a set of output addresses belong to the same owner. In other words, CoinJoin Sudoku enables to *Reduce* the anonymity set for participants, and to make it *much smaller* than the number of inputs and outputs. This attack gives an attacker a speedup compare to a classic "brute force" attack.

### Is this applicable to Mobius ?

After studying the CoinJoin Sudoku analysis, it turns out that is does not seem to be applicable **as it is** on Mobius.
Indeed, while SharedCoin splits payments into multiple denominations inside **the same** transaction, Mobius aims to split complex payments from Alice to Bob, into multiple transactions. Moreover, the sender is only present in the sender anonymity set and no change addresses
from the same sender are in the recipient anonymity set.

Let's reason from an example:
- Alice (Sender) wants to send Bob (Recipient) 1.23 ETH
- Mobius, splits the 1.23 ETH payment into 3 rings of size *N*, of respective denominations: 1ETH, 0.20ETH and 0.03ETH

In the case of SharedCoin, Alice's payment will be split in *M* payments, all included in the same transaction. Thus, if an attacker is able to infer that these payments all belong to Alice, he will be able to diminish the size of the anonymity set drastically.
Indeed, if we denote by *I* the size of the input set (*I = |inputs|*), and by *O* the size of the output set (*O = |outputs|*), then if an attacker is able to infer that *M* inputs and *R* outputs belong to the same user, he would be able to reduce the *Anonymity* drastically, going from *I* to *I-M* and from *O* to *O-R*.
See [image of the SharedCoin attack on the CoinJoin Sudoku website]

Thus, it appears that the weakness of the SharedCoin approach belongs in the fact that they introduce many times the same users into each anonymity sets, which gives some hints to leverage an attack.

However, in the case of Mobius **EACH RING ACTS AS AN ANONYMITY SET**. Thus, if Alice's payment of 1.23ETH to Bob get split to 3 rings, Alice will be present only once in every ring. An attacker, would be able to find out that Alice is sending money over multiple rings, **B
UT** she is going to be included only once in each ring. Thus, an attacker cannot reduce the anonymity as in SharedCoin. Moreover, SharedCoin was implemented on top of Bitcoin, and was thus using UTXOs. Thus, the sender needed to have change addresses in the case where his in
put was superior that the targeted amount of the exchange. Thus, a compromising the sender's identity resulted in narrowing down the anonymity sets of senders and recipients. As Mobius is a set of smart contracts residing on the Ethereum blockchain, the UTXO scheme does not apply anymore and no change addresses are necessary anymore. Thus, the anonymity set of the recipients cannot be reduced as simply as it is in CoinJoin Sudoku.

The entire security mechanism behind Mobius relies on 'unique ring signatures', 'stealth keys' and 'stealth addresses'.
- Unique ring signatures: Guarantee that the anonymity of the recipient is not revealed when she does the withdrawal + Prevents a malicious recipient from doing multiple withdrawals
- Stealth keys enable the sender (Alice) to protect the recipient by deriving a stealth public key from the recipient master public key. This key is used to compose the ring, and the 'stealthiness' property ensures that any stealth address are distributed at random (ie: indistinguishability between stealth keys and randomly generated keys).
- Stealth addresses ensures that the recipient's (Bob) identity is not revealed when he tries to withdrawal his funds.

Thus, even if Alice and Bob's keys came to be revealed during an exchange, the ambiguity set would just be diminished by 1.

Let's consider the following cases:
1. Alice does one payment of 1ETH to Bob, through *ONE* ring of size *N* and denomination 1ETH
2. Alice does multiple payments of 1ETH to Bob, through *ONE* ring of size *N* and denomination 1ETH
3. Alice does multiple payments of 1ETH to Bob, through *MULTIPLE* rings of size *N* and denomination 1ETH
4. Alice does one payment of 1.23ETH to Bob, through 3 rings of respective denominations 1ETH, 0.20ETH and 0.03ETH
5. Alice does multiple payments of 1.23ETH to Bob, through *MULTIPLE* rings of respective denominations 1ETH, 0.20ETH and 0.03ETH

During an attack, the attacker would be interested in answering:
- Question 1: "Which recipient (of the recipients set) is Alice exchanging money with ? (Interest in finding the link between sender and recipient)"
- Question 2: "What is the identity of the recipient Alice is interacting with ?"

Answering Question 1: Would require the attacker to be able to differentiate between recipients (distinguish Alice intended recipient among the set of recipients). This piece of information is obfuscated by the fact that Bob (Alice's intended recipient) does not claim his funds directly to Alice. He does a withdrawal on the Mixer, and thus, ends up with the funds of one of the sender (randomly attributed, see the `msg.sender.transfer` instruction in the Mixer) + 'stealthiness' implies that the distribution over derived keys and over randomly generated keys are equal. Both Mixer and stealthiness protect information leakage for the question1.

Assuming one knows which recipient of the recipients set Alice is interacting with, answering question 2, would require the attacker to be able to extract the identity of the user from his stealth address. However, this is not possible because of the way addresses are computed in Ethereum. Addresses are hash of public keys (one-wayness of hash function guarantees that one cannot get the pre-image given the output of the hash function + the output of the hash function is considered uniform at random (Hypothesis of the random oracle model)), and public keys are derived from private keys. However, since stealth addresses used in Mobius, are derived from stealth keys, the attacker would need to get the pre-image of the hash, and then find the private key associated with the public key used to hash the address. Thus, one would need to break the DLP.

Assuming that the sender and the recipient are hidden, and that Mobius runs on top of an anonymous network such as Tor. The following pieces of information remain accessible by the attacker:
- Amount of the transfer
- Timing information: Time at which a function call was triggered
- Gas information: Amount of Gas used by a function call. This can be useful to infer whether a function call has failed (revert), or in order to infer the function that has been called. In fact, all functions (Deposit and Withdraw) have a specific Gas fingerprint.
- Events triggered by the Mixer: An attacker has access to all events emitted by the Mixer contract. Thus, an attacker can know when a Deposit/Withdraw has occurred, when a ring is ready (a withdraw() can be done), when a ring is deleted, and he can get the ring GUID and ring message form the "MixerReady" event. Such information can be used by a malicious user in order to know when to attack for instance.
- The remaining data of the transaction object/block object

Let's take *N = 4* for the rest of the section:

#### Case 1

A passive attacker will see:

|Address|Action|Amount|
|-------|------|--------|
|Alice|Deposit|1|
|Charlie|Deposit|1|
|George|Deposit|1|
|Eve|Deposit|1|
|Recipient1|Withdraw|1|
|Recipient2|Withdraw|1|
|Recipient3|Withdraw|1|
|Recipient4|Withdraw|1|

Since Alice protects Bob's anonymity by using a stealth public key, and since, Bob generates a temporary address from a stealth private key, his identity is not revealed. Thus, Bob is indistinguishable from the other recipients.
Bob's privacy is conserved.

_Note:_ Being able to compromise a stealth address (ie: infer the user behind this address) is as hard as solving the DLP.

#### Case 2

A passive attacker will see:

|Address|Action|Amount|
|-------|------|--------|
|Alice|Deposit|1|
|Alice|Deposit|1|
|Charlie|Deposit|1|
|Eve|Deposit|1|
|Recipient1|Withdraw|1|
|Recipient2|Withdraw|1|
|Recipient3|Withdraw|1|
|Recipient4|Withdraw|1|

Here the attacker sees that Alice does 2 payments in the same Ring, but once again, it is hard to establish any relationship between recipients. The attacker could not know whether Alice sends 1ETH to 2 different recipients, or whether she sends 1 payment of 2ETH to Bob (1 recipient only).

What if the attacker uses timing information to try to leak the relationship between Alice's recipients ?
In the case where Alice wants to do a payment of 2ETH to Bob through this ring of size 1, then an attacker might use the fact that the funds were deposited at time 't' and 't + delta', and withdrawn at time 't'' and 't' + delta'', in order to infer a link between the different addresses of the recipient, and thus infer that the recipient is a single person. However, this is all that an attacker can infer, however in the case where Alice wants to send 1000ETH to Bob through a ring size of 1001, then the timing analysis could help an attacker to infer that 1000 of the addresses of recipients belong to the same user, reducing the anonymity set drastically (like in SharedCoin, or even worse). Thus, we absolutely don't want Bob (the recipient) to have many entries in the ring. This is why it has been decided that a public key can only exist in one ring at a time (see: `require( 0 == uint256(m_pubx_to_ring[pub_x]) );`). If Alice was to derive another stealth public key for Bob in order to send another payment for Bob in the same ring, the 'require' would be satisfied (the newly generated stealth public key would not be in the ring), but, she could give the opportunity for an attacker to reduce the anonymity set by carrying out a timing analysis.

#### Case 3 4 5

Same thing, if Alice wants to send 3ETH to Bob through 3 different rings of size 1, then an attacker could use the fact that Alice has done a Deposit in 3 rings in a time interval of '[t, t + delta]', with 'delta' little enough. Then one could infer that it has been a payment
splitting from Alice to Someone else. Then the attacker would just need to observe the time the withdrawals are made. If the 3 withdrawals are done at nearly the same time, then the attacker can infer that Alice is in fact sending money to a single entity. However, the identity of the recipient remains protected by cryptographic hard problems. The question is: "To which extent do we consider that this timing analysis matters ?" Is the fact that the attacker is able to infer that Alice is sending money to a single recipient considered as a privacy violation ?

Note that this attack can be made even worse in the case where 2 parties want to exchange big denominations of ETH. Indeed, since Mobius needs rings to be filled in order to allow the recipients to withdraw, some latency is being introduced in the system.
Thus, if Alice wants to exchange an enormous amount of money with Bob, 2 scenarios are possible:
- Case 1: Alice and Bob are not in a hurry and can wait for the transfer to be done. Thus, Alice will send a Deposit of the entire amount of money to the Mixer. The Mixer will then create a ring of the specified denomination. Then Alice and Bob will have to wait for the ring to be full in order to withdraw the funds. *Problem:* If the payment denomination is too specific, the risk is that the payment is going to remain locked on the contract "forever", or at least for a very long time. Moreover, an important information leakage occurs in this case. Indeed, while the timing can barely be used in this case, the attacker still has access to the denomination of the payment, and can use it to de-anonymize the recipient

In such case, timing information leaks little hints about the recipient relationship. In the
- In the case where both recipients withdraw their funds with a sufficient time gap, no timing information could be effectively used by the attacker to try to link both recipients.

## Possible improvements

- Implement Confidential Transactions (see: https://github.com/clearmatics/mobius/issues/37) to hide the amount of the transactions.
- Use anonymity networks such as Tor in order to prevent IP-based attacks (Possible attack scenarios in public networks, **BUT ALSO** insider attacks in private network with private IP etc.)
- Find an alternative to the current model which requires recipient to pay gas to Withdraw. This introduces links between recipient's addresses, and can be used to de-anonymize the recipient despite the use of stealth addresses (same scenarios might also be applicable to the
sender)
- Find a solution to the events broadcasting. As it is implemented today, the Mixer emits events each time a Deposit/Withdraw is made. This can be used by an attacker to monitor the activity of the ring. Thus, even someone who is not involved in a payment in Mobius could simply declare a "watcher" and receive all events emitted by the Mixer. As it is the intrinsic nature of Blockchain to store all transactions (and thus events) in the public ledger, one question would be to know whether, we could find a way to hide to arguments of the 'MixerReady'
event (the ring GUID and the ring message) to the parties that are not involved in the exchange. However, a myriad of problems seem to be raised by this potential solution. How would it be implemented ? (Is it even possible ?) How would this be a threat to privacy of the par
ties involved in the payment ? An attacker might be able to use another side channel source of information here, which would be the absence and presence of information. In such a case, if an attacker (lacking the ring GUID and ring message in his 'MixerReady' event were to kn
ow that someone received this pieces of data, then he would directly know that this "someone" is doing a payment in the ring !)
- Have multiple rounds of mixing/multiple layers of Mixers (of different sizes ?) in order to spread payments **RANDOMLY** among these internal rings. This should spread the attacker's payments over a random number of rings, and thus make his attack way more difficult. **Problem:** this solution adds more latency to the system (increases the time to process a Tx, and the gas cost). Having multiple rounds of mixing would allow decreasing drastically the probability of an attacker inferring the identity of the recipient.

## Vulnerabilities

- As mentioned here: https://github.com/clearmatics/mobius/issues/12, withdraw messages can be replayed.
While the success of the message replay depends on the recipient's mistakes (he didn't specify enough gas for the withdraw() to be done for instance), other potential attack scenarios might enable the attacker to lead the honest recipient's withdraw being reverted; giving the opportunity for the attacker to replay the message.
Take for example the case where an active attacker observes the activity of the Mixer on the network until he receives a 'MixerReady' event. After receiving the 'MixerReady' event, the attacker knows the ring that is being full, and thus can target his attack.

Note that the profitability of the attack depends on the ring denomination that is being targeted, because the denomination of the ring corresponds to the value the attacker might be able to steal. Since the contract code (assumed to be public knowledge due to the public access
to the blockchain) shows us that the ring denomination matches the value sent in the transaction, one attacker could gain valuable information about the state of Mobius (as a whole/including all rings), by observing the deposit requests and the value field of these transactions, on the network. By counting the number of deposits, observing their value and counting the number of withdrawals, an attacker might be able to craft a "map" of all the rings in the Mixer, and their state (how many members are participating at time 't' for instance). Since the 'RING_SIZE' is public knowledge (part of the contract), a simple computation would be:
```bash
StateOfRingsOfDenominationX = numberOfObservedDepositOfValueX / RING_SIZE
```
When the entire part of 'StateOfRingsOfDenominationX' corresponds of the number of *FULL* rings of size 'RING_SIZE' and of denomination 'X' (we call this number 'nbFullRing'), and the decimal part of 'NumberOfRingsOfDenominationX' leaks the number of participants in the ring
'nbFullRing + 1'. This state analysis of Mobius again gives some power to an attacker who could craft a Sybil attack in the case where he knows that only one person is actually participating in one ring. The problem here is that in a private network, a group of attackers could collude to de-anonymize an honest recipient, since they would have the opportunity to carry out a successful Sybil attack (de-anonymizing the only "honest" participant of the ring) whenever they see a ring containing only one entry. Thus **de-anonymizing the honest party**
.

Going back to the message replay attack, an attacker might be able to know the denomination of a ring, the ring GUID and the ring message. Then the active attacker could watch the first validated withdrawal and then **flood** the network with the same withdraw call. Looking a
t the code, this call will fail short because the ring signature as already been used in order to retrieve the funds, so this will cause a revert(), and the attacker will have to send a *HUGE* amount of "malicious" withdraw requests in order to fill blocks with such malicious requests (by meeting the block gas limit for instance). The goal here would be to have a honest withdraw request not being executed (put into the tx pool), and to make the gas price vary with a flood of malicious request (the miners are going to miner in priority the Tx with the highest gas). If an attacker can manage to make the gas price increase while the honest withdrawal is in the txpool, one could hope that once the honest withdraw is gong to be executed, it will run out of gas (because at time 't' when the withdraw() request has been created
- before the attack - the gas specified was sufficient to ensure that the function would be executed (based on the gas price at this time), BUT at time 't+1', after the attacker has made the gas price increase, the gas to execute the withdraw() function has increased so the withdraw function requires more gas to be executed). Thus, the attacker can just wait for the honest withdraw to be reverted and replay the Withdraw() in order to steal the money from the recipient. While this will cost a lot of money to the attacker, a success in this attack could make him steal a lot of money ! (Actually I don't know if this is possible to influence the gas price like this. Do further research to see if this would be applicable).

Another scenario to carry out malicious Withdraw replay, would be for a malicious user to flood the blockchain/txpool as explained above, in order to make the honest withdraw stuck in the txpool so that the attacker can have time to inspect the txpool and extract the ring signature from it in order to do the withdraw() before the honest one (The attacker can "make sure" that his request will be validated before the honest one by providing an enormous gas. Thus, miners will prioritize the malicious request among the honest one). (Again, is this possible to inspect the TXPool like this ? Maybe only miners are able to do it, in such case the attack would only be possible by malicious miners, but still, this is a major problem).

- Overall, Mobius is too exposed to side channel attacks.
While the cryptography used is known to be strong, an attacker could still access the denominations and time of the payments in order to infer valuable information. Moreover, the fact that the recipient needs to have Ether in order to call the withdraw() function means that he needs to send some funds from one of his address to his stealth/temporary address. This links the stealth address with the recipient's "known" addresses, and thus enables an attacker to infer the ownership of the stealth address. A similar problem happens if the sender wants
to send funds from a stealth address (he needs to have funds to send and to call the deposit function, which links the stealth address to the sender's address).
- *Timing analysis* can be carried out on the deposit and withdraw events (see cases above)
- *Frequency analysis* along with *denomination analysis* can be carried out in order to infer the **Nature of the payment**. Example if an attacker is able to see a payment of 2000pounds sent to X to Y every last day of the month, one can infer from the repetition of this transfer, that this is a payroll and thus can aquire valuable knowledge on both sender and recipient (same example in the case of a rent for instance). Using additional sources of information, the attacker could be able to threaten the privacy of both parties. Indeed, if by any mean the attacker managed to know the sender (the company), the attacker could be able to infer the recipient using his own knowledge. If the attacker has worked as an intern for the company before and was paid 2000pounds/month at the time, and if he knows that he was the
employee with the smaller wage, then by knowing that his friend Charlie has replaced him in the company to do his internship, then the attacker knows with a high probability that Charlie is the recipient of the payment.
Same reasoning apply in the case where we have a private network of banks using Mobius to anonymize their transactions. If half of the members are Chineses banks, then if an attacker sees a transfer that is done (timing information accessible) the day of Chinese new Year then, the attacker can "know" that the sender of this payment is unlikely to be a Chinese bank. Thus, he can diminish the ambiguity set drastically using his own knowledge, coupled with the timing information publicly available.
- *Denomination analysis*: Allow an attacker to gain some knowledge about the potential nature or activity of a sender/recipient. For instance, a payment equivalent to 1billion dollars is very unlikely to involve a "normal" person, or a little company. Thus, the attacker
can infer that it might involve governments/banks or big companies, and thus narrow down his research to theses potential parties.

- IP tracking is possible in the case where Mobius is used alone (without Tor, or whatever anonymous network solution).
The goal here is to verify that using Mobius **along with Tor** is still practical. Since we know that zk-SNARKS are pretty slow, the goal here is to know the nature of the relation 'R' in:
'''bash
overhead(Mobius) + overhead(Tor) R overhead(zk-SNARKS)
'''
If 'R' is '<', then it might be worth to try to improve the design of Mobius. If we figure out that 'R' is '>' then, Mobius might not be a suitable solution.
_Note:_ IP tracking can be carried out either in a public network (in the case where an attacker could connect to every node in the P2P network, and know who's the sender of a specific transaction), or even in a private network (with private IPs and so on), in the case of an insider attack.

- Sybil attack could happen. One malicious user (with many identities on the network) or a group of malicious users could collude in order to constitute the 'N-1' entries in the ring and de-anonymize the only honest party.

## Resources

- http://www.coinjoinsudoku.com/advisory/
- https://medium.com/@nopara73/new-bitcoin-anonymity-technique-the-clusterfuck-wallet-d48aa1787324
- https://en.bitcoin.it/wiki/Friendly_addresses_with_enhanced_privacy
- https://github.com/monero-project/mininero
- https://elementsproject.org/elements/confidential-transactions/
- https://github.com/nopara73/ZeroLink/
