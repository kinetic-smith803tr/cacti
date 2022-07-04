<!--
 Copyright IBM Corp. All Rights Reserved.

 SPDX-License-Identifier: CC-BY-4.0
 -->
# Asset Exchange - HTLC Protocol Units in Corda Networks

- RFC: 02-006
- Authors: Krishnasuri Narayanam, Sandeep Nishad, Venkatraman Ramakrishna, Dhinakaran Vinayagamurthy
- Status: Proposed
- Since: 25-Nov-2020

## Generic Corda Network
Below figure depicts the different components of a Corda network. Primarily it consists of the infrastructure used for the creation of the network and the distributed applications (CorDapps) deployed on the network. Any such CorDapp is a combination of contracts, flows and a client component to interact with the network.
<img src="../../resources/images/generic-corda-network.png" width=80%>

## Weaver enabled Corda Network
Below figure depicts the different components of a Corda network with Weaver adaptations (highlighted in _green_ color). It requires changes in both infrastructure and CorDapp (contracts, flows, and client) layers. However, not all these adaptations are needed to demonstrate asset exchange protocol. For example, changes to infrastructure layer (addition of _Relays_) and changes to client layer (addition of _Identity Services_ and _Drivers_) are only needed to demonstrate _data sharing_ and _asset transfer_ protocols.
<img src="../../resources/images/weaver-enabled-corda-network.png" width=80%>

### Details of adaptations
The ownus on the changes required to made lies both on the application developer (as Weaver is agnostic to the client application) and on Weaver as the platform provider.

#### Responsibilities of CorDapp developer

- Asset contract must be augmented with the ability to verify lock, claim, and unlock requests (using Weaver libraries)
- Asset contract also should provide a function to create a state using _StateAndRef_ with owner passed as argument.
- Create following flows to support lock, and claim of an asset (using Weaver SDK):
  - UpdateOwnerFlow: Takes _StatePointer_, and returns _Asset State_ with updated owner, where caller will be the new owner.
  - RetrieveStateAndRef: Takes (assetType, id) for non-fungible assets or (assetType, quantity) for fungible assets as arguments, and returns the _StateAndRef_ for the corresponding asset.
- Add client support:
  - Endpoints: lock, claim, unlock, and query status of, an asset (using Weaver SDK)
  - Endpoints: receive hash locks and secrets from corresponding app in the other network
  - Send: hash locks and secrets to corresponding app in the other network

#### Responsibility of Weaver
- HTLC states maintained in vaults
- Interoperation CorDapp to manage bulk of lock, claim, and unlock flows

## Weaver HTLC implementation approach for Corda network
Below we describe the approach for the implementation of asset exchange between Alice & Bob using HTLC that requires only non-validating notary.
- Lock transaction: Consumes an input *Asset State* and produces *HTLC State* as the output. Since the claim/unlock later happens in the same ledger, a reference to the consumed *Asset State* is maintained as a Corda *StaticPointer* instead of copying the entire *Asset State* object.
  - both parties (Alice & Bob) are owners of the _HTLC State_ (this prevents any of these parties to cheat the other)
<img src="../../resources/images/asset-exchange-corda-lock.png" width=80%>
- Cliam transaction: Consumes an input *HTLC State* and produces *Asset State* as the output. Checks the validity of the hash-preimage and timout as part of a Corda contract _command_. The Corda _flow_ that implements this transaction triggers a _subFlow_ to create asset object as per _StateRef_ with owner set to the party claiming (Bob).
  - The _subFlow_ will be part of the client corDapp, but not part of the interoperation corDapp of the Corda network.  
<img src="../../resources/images/asset-exchange-corda-claim-unlock.png" width=100%>
- Unlock transaction: Carried out by Alice after expiry of the timeout. It is similar to Claim transaction except that the _owner_ of the _Asset State_ is set to a party who performed locking (Alice).

All the above transactions collect the consent (signature) from both parties (Alice & Bob) for the execution completion. This helps:
- to ensure that the revealed preimage matches the hash in a claim transaction
- to guard against malicious lockers unlocking the assets illegally in a unlock transaction

A non-validating notary used in this approach doesn't check the validity of the transaction, but only ensure to prevent _double spending_ by the parties. This ensures the privacy of the transaction data.


## Fair Exchange using Hashed Time Locked Contracts in Corda
Corda has a number of mechanisms built in to the protocol that make implementing HTLCs conceptually straight forward: 1) a general mechanism for conditionally locking assets 2) a mechanism for constraining the validity of certain actions to a time windows 3) a mechanism for trigger actions based on time events 4) Composite keys as a way of flexibly specifying which combination of parties owns and manages a state.

### Background Concepts

#### Encumbrance
  In Corda, additional constraints can be associated to states by attaching an Encumbrance State to them. Such an encumbrance, would have its own validation contract that overlays additional checks that can be used to restrict actions on the state. An encumbrance is attached and detached from a state through transactions.

#### Time Window
Corda supports the ability to constrain transactions to a defined time window. In the context of HTLCs this capability can be employed to specify the time range in which coin redemptions can occur, and the time point after which a refund claim is valid.

#### Time Triggered Actions
Corda supports the ability to schedule specific actions in a state at a specified time. In the context of HTLCs, this could be used to automatically process refunds once the HTLC expires, if claims haven't been submitted up to that point.

### HTLCs in CordApp
To create a Hashed Time Lock Contract in Corda, we need a generalised encumbrance state that encodes parameters of the HTLC agreement (i.e. time window, secret hash and identities of parties), and an associated contract which encodes the relevant validation logic (i.e. a state can be claimed by a counter party with a pre-image within a time window or redeemed by its original owner after). Each of these is briefly discussed below:

#### Hash Lock Encumbrance State
A generalised state class that encodes the properties of the HTLC such as the image of the secret, the time window within which a counter party can redeem the asset, and the public key of all involved parties as well as a reference to the binding contract logic. This state will be attached to an asset as an encumbrance, to conditionally lock the underlying asset.

#### Hash Lock Encumbrance Validation Contract
The validation contract ensures that all attempts to spend the underlying asset is validated against the conditions of the hashed lock encumbrance state. That is, it ensures that only the owner or the designated counter party can make claims against the event, that the counter-party can only claim the state upon presentation of the pre-image of the stored secret within the specified validity window, and that the owner can only claim a refund of the asset if the specified time period has elapsed.

#### Process
The procedures for setting up an HTLC one one Corda network, which would need to be mirrored in the counter party network, involves the following:
- Party A and B agree on terms of the contract (i.e. secret, time window, asset amount etc.)
- Party A creates a transaction that takes its asset state as input and produces i) a hash lock encumbrance state and ii) the asset state with a reference to the encumbrance. Party A sends this transaction to Party B.
- **Claiming**: Party B submits a transaction to claim the locked asset with the pre-image of the secret. If the pre-image is valid and the transaction is within the defined time window (as validated by the encumbrance contract), the output of the transaction will be a new state representing the asset with Party B as its owner that no longer has the encumbrance state attached to it.
- **Refund**: Party A submits a transaction to claim back its locked asset. If this claim occurs after the defined window has elapsed, then a new state representing the state with Part A as the owner is output that no longer has the encumbrance state attached to it.

Both claiming and refunding transactions can be performed unilaterally because during the locking phase the asset is associated with a Composite key of the two parties.

![Corda HTLC](../../resources/images/cordapp-htlc.png)

### Generalisability
The hash lock encumbrance state and associated contract can be offered as reusable pieces as part of Weaver. These pieces are largely agnostic of the specifics of the application. They can further be instrumented to *emit* custom Weaver events making automation of the orchestration of cross-chain HTLCs possible.
