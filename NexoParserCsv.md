The direct export from Nexo is supported.

The following assumptions were made for parsing the Nexo file:  
Classification is done via the type column.

| chain.report-Transaction | Nexo type | Issues |
|-----------|-----------|-----------|
| Cashback | 'Exchange Cashback' | - |
| Deposit | 'Deposit To Exchange', 'Top up Crypto' | - |
| Staking | - | - |
| Withdrawal | 'Withdrawal' | - |
| Referral_Rewards | - | - |
| Trade | 'Exchange' | - |
| Payment | 'Withdraw Exchanged' | - |
| Airdrop | - | - | 
| Lending | 'Interest', 'Fixed Term Interest' | - |
| Other_Income | 'Referral Bonus' | - |


The following transactions are not included in the final chain.report file:
| Nexo-Transaction | Assumed Purpose / Reason for exclusion |
|-----------|-----------|
| 'Exchange Deposited On' | ??? |
| 'Unlocking Term Deposit' | This moves crypto out of deposit (internal transaction) |
| 'Locking Term Deposit' | This moves crypto in deposit (internal transaction) |
| 'Credit Card Fiatx Exchange To Withdraw' | Convert Fiatx -> Fiat (internal handling for Fiat currencies) |
| 'Credit Card Fiatx Authorization' | Card Authorization, no Fiat tracking |
| 'Credit Card Fiatx Refund' | Card refund, no Fiat tracking |
