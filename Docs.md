# Policy: (Psuedo-)Ephemeral Anchors

Context for idea here: https://bitcoinops.org/en/topics/ephemeral-anchors/

Implementation: [#23](https://github.com/bitcoin-inquisition/bitcoin/pull/23)

For first stage deployment, the plan is to deploy support for `OP_TRUE` outputs as a standard
output type, and allow these outputs to be dust and still relayed. Unlike the proper
Ephemeral Anchors proposal, this does *not* require spending of the output in the package
setting. This means it doesn't have all the desired anti-pinning properties and contirbutes to dust,
but allows for basic testing of this transaction pattern type. Once V3/package relay is deployed, the rest
of Ephemeral Anchors logic can be pulled in.

# Policy: Annex data support

Implementation: [#22](https://github.com/bitcoin-inquisition/bitcoin/pull/22)

This is a strict subset of [Always Look On The Bright Side of the Annex](https://github.com/bitcoin-inquisition/bitcoin/pull/9) which allows up to 126 WU of data payload over a transaction, in standardness rules.
This should allow for basic experimentation in specific use-cases, without allowing transaction malleability beyond
129 WU total, since taproot/tapscript signatures only commit to the annex in their own input. 

