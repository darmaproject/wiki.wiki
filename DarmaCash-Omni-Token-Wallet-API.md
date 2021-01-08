
# Wallet Anonymous Token API

## **issue_token**

Input:

```json
{
	uint64 `json:"amount"`
	string `json:"symbol"`
	string `json:"name"`
	uint64 `json:"limit"`
	string `json:"limit_type"`
	string `json:"address"`

	uint64 `json:"mixin"`

	bool `json:"get_tx_key"`

	bool `json:"do_not_relay"`
  bool `json:"get_tx_hex"`
}
```

Output:

```json
{
		uint64 `json:"fee"`
		string `json:"tx_key"`
		string `json:"tx_hash"`
		string `json:"tx_blob"`
		uint64 `json:"destroy"`
}
```

Example:

```json
{
	"jsonrpc":"2.0",
	"method": "issue_token",
	"params": {
				"symbol": "BTC",
        "name": "Bitcoin",
        "amount": 100000000000000,
        "limit": 1,
        "limit_type": "min",
        "mixin": 6,
        "get_tx_key": true,
        "get_tx_hex": true,
        "address": "dST1KNnZhT8Fnr1sZr5eDy9jVERTLeFa2SLwdt3UCquUDH7QHGFWb141xP8FEEYszoZTDUR2BHYFjEhrPthSc4pU23Bn5dYZY9"
	}
}
```

amount is in 8-digit decimal form, 100000000000000 = 1,000,000.00000000
For more information, please check [`transfer`](https://github.com/darmaproject/wiki/blob/master/Wallet-RPC-Documentation.md#transfer) API.

## **transfer_token**



Input: 



```json
{
	[]Destination `json:"destinations"`
	uint64        `json:"fee"`
	uint64        `json:"mixin"`
	uint64        `json:"unlock_time"`
	string        `json:"payment_id"`
	string        `json:"symbol"`
	bool          `json:"get_tx_key"`
	uint64        `json:"priority"`
	bool          `json:"do_not_relay"`
	bool          `json:"get_tx_hex"`
}
```

Output:  

```json
{
		 uint64 `json:"fee"`
		 string `json:"tx_key"`
		 string `json:"tx_hash"`
		 string `json:"tx_blob"`
}
```


Example:

```json
{
	"jsonrpc":"2.0",
	"method": "transfer_token",
	"params": {
        "destinations": [{"address": "dTvPqmgvatbjNWEcbdtru84yS6JUCh2fF6RwXf7Pt6dFbxxJaaWLk2Ga51B3KCRnni3yNvykqiFTMTqKdGxuHg3m12s5WbxXt", "amount": 2200000000}, {"address": "dST19xiLGj9ZrTCo87feujEebn57wPxEAKPtSgms3zjc9DECWPUUAYNdFQV4hrydFXEjS2dG8BrveF2w18N8hUiJ83DCnak5oJ", "amount": 3300000000}],
        "mixin": 5,
				"symbol": "BTC",

        "limit": 2,
        "limit_type": "min",
        
        "get_tx_key": true,
        "get_tx_hex": true
	}
}
```

For more information, please check [`transfer`](https://github.com/darmaproject/wiki/blob/master/Wallet-RPC-Documentation.md#transfer) API.

## **list_token**

Example:

```json
{
	"jsonrpc":"2.0",
	"method": "list_token",
	"params": {
	}
}
```

## **token_balance**

Input:

```json
{
		Symbol string
}
```

Output:

```json
{
	string `json:"symbol"`
	string `json:"id"`
	uint64 `json:"locked_balance"`
	uint64 `json:"unlocked_balance"`
}
```

Example:

```json
{
	"jsonrpc":"2.0",
	"method": "token_balance",
	"params": {
		"symbol": "BTC"
	}
}
```

For more information, please check [`getbalance`](https://github.com/darmaproject/wiki/blob/master/Wallet-RPC-Documentation.md#getbalance) API.

## **get_token_transfers**

Input:

```json
{
	bool   `json:"in"`
	bool   `json:"out"`
	bool   `json:"pending"`
	bool   `json:"failed"`
	bool   `json:"pool"`
	bool   `json:"filter_by_height"`
	uint64 `json:"min_height"`
	uint64 `json:"max_height"`
	int8   `json:"tx_type"`
	string `json:"symbol"`
}
```

Output:

```json
{
		 []TransferDetails `json:"in"`
		 []TransferDetails `json:"out"`
		 []TransferDetails `json:"pending"`
		 []TransferDetails `json:"failed"`
		 []TransferDetails `json:"pool"`
	}
```

Example:

```json
{
	"jsonrpc":"2.0",
	"method": "get_token_transfers",
	"params": {
		"in": true,
		"out": true,
    "pool": true,
    "pending": true
	}
}
```

For more information, please check [`get_transfers`](https://github.com/darmaproject/wiki/blob/master/Wallet-RPC-Documentation.md#get_transfers) API.

