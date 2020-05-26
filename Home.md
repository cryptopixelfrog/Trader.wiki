`
Get some kETH at https://github.com/kovan-testnet/faucet

$ truffle migrate --network kovan

Starting migrations...
======================
> Network name:    'kovan'
> Network id:      42
> Block gas limit: 10000000 (0x989680)


1_initial_migration.js
======================

   Deploying 'Migrations'
   ----------------------
   > transaction hash:    0x318393cb70a80efdc8fb5c51068aeec37f1ef3c2bd12f28ebd47017f4a490555
   > Blocks: 1            Seconds: 4
   > contract address:    0x0E0096B87dcD8950FbF3d02B1853F3504da56297
   > block number:        18730814
   > block timestamp:     1590516000
   > account:             0x174B3C5f95c9F27Da6758C8Ca941b8FFbD01d330
   > balance:             1.60631722602
   > gas used:            225237 (0x36fd5)
   > gas price:           5 gwei
   > value sent:          0 ETH
   > total cost:          0.001126185 ETH


   > Saving migration to chain.
   > Saving artifacts
   -------------------------------------
   > Total cost:         0.001126185 ETH


2_deploy_contracts.js
=====================

   Deploying 'AaveKyberToUniswapWbtc'
   ----------------------------------
   > transaction hash:    0x3571c0701d002abacba4e971b8177e2b74e305fff15c3c27062fd36b5347d10c
   > Blocks: 1            Seconds: 4
   > contract address:    0x81AdD3f7Dc7175E414aC08F9B476EC8109465951
   > block number:        18730817
   > block timestamp:     1590516016
   > account:             0x174B3C5f95c9F27Da6758C8Ca941b8FFbD01d330
   > balance:             1.60225498602
   > gas used:            770085 (0xbc025)
   > gas price:           5 gwei
   > value sent:          0 ETH
   > total cost:          0.003850425 ETH


   Deploying 'KyberToUniswapWbtc'
   ------------------------------
   > transaction hash:    0x1c058c0a8f3632c1296b599670a2fc3205cfdfaf26c7396e1d36607c892819b0
   > Blocks: 1            Seconds: 4
   > contract address:    0x1c572c928D8c8980F50fCbC534F066F4c0FA81F2
   > block number:        18730819
   > block timestamp:     1590516028
   > account:             0x174B3C5f95c9F27Da6758C8Ca941b8FFbD01d330
   > balance:             1.59933775102
   > gas used:            583447 (0x8e717)
   > gas price:           5 gwei
   > value sent:          0 ETH
   > total cost:          0.002917235 ETH


   > Saving migration to chain.
   > Saving artifacts
   -------------------------------------
   > Total cost:          0.00676766 ETH


Summary
=======
> Total deployments:   3
> Final cost:          0.007893845 ETH

chris$


AaveKyberToUniswapWbtc.sol
>> https://etherscan.io/tx/0xc0276c7427aaea732967fae4aef8412d6b53d8ff5bde203a70cd7368c5ae36f2
0xabf70eecc4ac79e8ec16e46c1656d20c65248d96
Metadata of "aavekybertouniswapwbtc" was published successfully.
browser/AaveKyberToUniswapWbtc.sol : 
dweb:/ipfs/QmYHKogtH8FL8fkeHHcJ4v2DvU7UwAX1C5ggznVWtXHhz9
metadata.json : 
dweb:/ipfs/QmPkRDdAp4UsoygSMcBZpJBKfd1AH1zLity6oXAtTBuNZV

KyberToUniswapWbtc.sol
>> https://etherscan.io/tx/0x11e9b92454f3ff35370e9b6c114b75ea6d382fd3b6ce68eba3c11ec9be60f4a8
0xec7afe503bd527090d8924271d86e87f709bf760
Metadata of "kybertouniswapwbtc" was published successfully.
browser/KyberToUniswapWbtc.sol : 
dweb:/ipfs/QmecF8VukvdYE37WH3LbADDDCGmmTHf8J1wKm8RTYqM8ZA
metadata.json : 
dweb:/ipfs/QmY1Cyt76dFhqzk4S2MFioFH5MQ9DHddza7TaPEFCFjMqa

`