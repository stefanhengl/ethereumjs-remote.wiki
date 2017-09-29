## Functions

<dl>
<dt><a href="#sendTransaction">sendTransaction(params)</a> ⇒ <code>Promise</code></dt>
<dd><p>Wrapper function that creates, signs, and sends a raw transaction.
transactions you send with this function will typically be state-changing
and thus be included in the blockchain</p>
</dd>
<dt><a href="#call">call(params)</a> ⇒ <code>Promise</code></dt>
<dd><p>Sends a message call to a contract. Use this function to read state variables
or to call constant functions</p>
</dd>
<dt><a href="#createSignedRawTransaction">createSignedRawTransaction(params)</a> ⇒ <code>Promise</code></dt>
<dd><p>Creates a raw transaction object and signs it with ethereumjs-tx.
The purpose of this function is to take care of the tedious formatting
and hex-encoding required for creating a raw transaction</p>
</dd>
<dt><a href="#sendRawTransaction">sendRawTransaction(rawTransaction, web3)</a> ⇒ <code>Promise</code></dt>
<dd><p>Promise based version of web3.eth.sendRawTransaction</p>
</dd>
</dl>

<a name="sendTransaction"></a>

## sendTransaction(params) ⇒ <code>Promise</code>
Wrapper function that creates, signs, and sends a raw transaction.
transactions you send with this function will typically be state-changing
and thus be included in the blockchain

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| params | <code>object</code> | object containing all required parameters |
| params.from | <code>string</code> | account that pays for the transaction |
| params.privateKey | <code>string</code> | the key of the account specified in 'from' |
| params.contractAddress | <code>string</code> | the address of the contract you want to interact with |
| params.abi | <code>array</code> | the abi of the contract you want to interact with |
| params.functionName | <code>string</code> | the name of the function you want to call |
| params.functionArguments | <code>array</code> | the arguments in an array |
| params.provider | <code>string</code> | the url of the provider of the remote node |
| params.value | <code>integer</code> | (optional) value in wei you want to send with this transaction |

<a name="call"></a>

## call(params) ⇒ <code>Promise</code>
Sends a message call to a contract. Use this function to read state variables
or to call constant functions

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| params | <code>object</code> | object containing all required parameters |
| params.contractAddress | <code>string</code> | the address of the contract you want to interact with |
| params.abi | <code>array</code> | the abi of the contract you want to interact with |
| params.functionName | <code>string</code> | the name of the function you want to call |
| params.functionArguments | <code>array</code> | the arguments in an array |
| params.provider | <code>string</code> | the url of the provider of the remote node |

<a name="createSignedRawTransaction"></a>

## createSignedRawTransaction(params) ⇒ <code>Promise</code>
Creates a raw transaction object and signs it with ethereumjs-tx.
The purpose of this function is to take care of the tedious formatting
and hex-encoding required for creating a raw transaction

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| params | <code>object</code> | object containing all required parameters |
| params.from | <code>string</code> | account that pays for the transaction |
| params.privateKey | <code>string</code> | the key of the account specified in 'from' |
| params.contractAddress | <code>string</code> | the address of the contract you want to interact with |
| params.abi | <code>array</code> | the abi of the contract you want to interact with |
| params.functionName | <code>string</code> | the name of the function you want to call |
| params.functionArguments | <code>array</code> | the arguments in an array |
| params.web3 | <code>Web3</code> | Web3 instance |
| params.value | <code>integer</code> | (optional) value in wei you want to send with this transaction |

<a name="sendRawTransaction"></a>

## sendRawTransaction(rawTransaction, web3) ⇒ <code>Promise</code>
Promise based version of web3.eth.sendRawTransaction

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| rawTransaction | <code>string</code> | signed and serialized transaction. Output from createSignedRawTransaction. |
| web3 | <code>Web3</code> | Web3 instance |
