YS 4/21/2018
Added testing code to randomly create block in 30-90 seconds, with local IP as TransactionID
Fixed a bug, transaction.go transactionIT should be TransactionID
Updated main.go tcp.go transaction.go

YS 4/19/2018
Added BLOCKINTERVAL=5 to .env
Added Timestamp in transactioin.go
Updated tcp.go to generate timestamp for transaction

YS 4/18/2018
Added temp_trans to main.go, to hold temp transactions that are not saved in blockchain yet

YS 4/16/2018
Break project to multiple files
Add transaction.go
Modify block.go to have transactions array
Modify TCP to accept new blocks in new format
Add nounce to block
Add DIFFICULTY in .env, 5 leading 0s now
Add POW

YS 4/14/2018
Updates:
Separated files to main, block, http, transaction;
Both Http TCP server starts when app is launched
HTTP Server port: 8881
TCP Server port: 9991

To see blockchain in browser:
http://localhost:8881

To add block and simulate TCP network:
in windows command terminal, go to nc(you may need download nc) folder, type
nc localhost 9991
and enter any sting(will be transaction ID for now)