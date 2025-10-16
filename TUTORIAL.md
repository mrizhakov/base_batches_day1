foundryup

forge init

forge create src/Greeting.sol:Greeter --rpc-url $BASE_SEPOLIA_RPC_URL --broadcast --private-key $PRIVATE_KEY --constructor-args "Hello Base Builders from 42 Berlin Blockchain"

Deployer: 0x0569da36fAcBc627E697548BcE3d9f46D981fF7E
Deployed to: 0x06EE2cF9E353988FCce9Af68b2A1e1747a145D84
Transaction hash: 0xb64a2f28a1957fa67e9bbaf88203b0e796685a10bb9b82e03dded99471731007

forge verify-contract --chain base-sepolia 0x06EE2cF9E353988FCce9Af68b2A1e1747a145D84 src/Greeting.sol:Greeter --verifier etherscan --etherscan-api-key $BASESCAN_API_KEY --constructor-args $(cast abi-encode "constructor(string)" "Hello Base Builders from 42 Berlin Blockchain")
