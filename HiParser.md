The following assumptions were made for parsing the Hi-Statement file:  
Classification is done via the description column (the only consistently available column in this mess).

| chain.report-Transaction | Hi-Description | Issues |
|-----------|-----------|-----------|
| Cashback | 'HI rebate' | - |
| Deposit | 'Crypto deposit', 'crypto receive', 'Crypto purchase' | - |
| Staking | 'Crypto staking yields （HI）' | - |
| Withdrawal | 'crypto send', 'Crypto withdraw' | The amount is always 0 and has to be fixed manually |
| Referral | 'HI referrer reward', 'HI referrer rebate' | - |
| Trade | 'buy Vault HI' + 'buy HI paid', 'Dust to HI' | - |
| Payment | 'Card consume', 'convert' | no Euro amount included in Hi export |
| Airdrop | 'crypto cashhash redeem' | | 

The following transactions are not included in the final chain.report file:
| chain.report-Transaction | Hi-Description |
|-----------|-----------|
| 'Vault HI daily release' | This is only releasing Hi from Vault into flexible. No change in money |
| 'Crypto earning stake' | This moves crypto into staking |
| 'Crypto earning release' | This moves crypto out of staking |

