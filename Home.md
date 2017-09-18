## Functions

<dl>
<dt><a href="#callContractFunction">callContractFunction(params)</a> ⇒ <code>Promise</code></dt>
<dd><p>Wrapper function that creates, signs, and sends a raw transaction</p>
</dd>
<dt><a href="#createSignedRawTransaction">createSignedRawTransaction(from, privateKey, contractAddress, abi, functionName, functionArguments, web3)</a> ⇒ <code>Promise</code></dt>
<dd><p>Creates a raw transaction object and signs it with ethereumjs-tx.
The purpose of this function is to take care of the tedious formatting
and hex-encoding required for creating a raw transaction</p>
</dd>
<dt><a href="#sendRawTransaction">sendRawTransaction(rawTransaction, web3)</a> ⇒ <code>Promise</code></dt>
<dd><p>Promise based version of web3.eth.sendRawTransaction</p>
</dd>
</dl>

<a name="callContractFunction"></a>

## callContractFunction(params) ⇒ <code>Promise</code>
Wrapper function that creates, signs, and sends a raw transaction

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

<a name="createSignedRawTransaction"></a>

## createSignedRawTransaction(from, privateKey, contractAddress, abi, functionName, functionArguments, web3) ⇒ <code>Promise</code>
Creates a raw transaction object and signs it with ethereumjs-tx.
The purpose of this function is to take care of the tedious formatting
and hex-encoding required for creating a raw transaction

**Kind**: global function

| Param | Type |
| --- | --- |
| from |  |
| privateKey | <code>string</code> |
| contractAddress | <code>string</code> |
| abi | <code>array</code> |
| functionName | <code>string</code> |
| functionArguments | <code>array</code> |
| web3 | <code>Web3</code> |

<a name="sendRawTransaction"></a>

## sendRawTransaction(rawTransaction, web3) ⇒ <code>Promise</code>
Promise based version of web3.eth.sendRawTransaction

**Kind**: global function

| Param | Type | Description |
| --- | --- | --- |
| rawTransaction | <code>string</code> | signed and serialized transaction. Output from createSignedRawTransaction. |
| web3 | <code>Web3</code> |  |