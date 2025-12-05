# my-token
This project is about creating my own ERC-20 token using Solidity in Remix IDE. I wrote the smart contract, compiled it, deployed it in the JavaScript VM, and tested all the basic token functions.

First, I created a new smart contract file in Remix and added the ERC-20 token code, which included the token name, symbol, decimals, total supply, and the functions transfer, approve, and transferFrom. I compiled the contract using Solidity 0.8.x and made sure there were no errors.

After compiling, I deployed the token using the JavaScript VM. Once deployed, I checked the balance of the main account and verified that the total supply was assigned to the deployer. I then used the transfer function to send some tokens to another address and confirmed that the balances updated correctly.

Next, I tested the approve function by allowing another account to spend tokens on behalf of the owner. After switching to the approved account, I used transferFrom to move tokens, and the transaction worked as expected. I also checked the allowance function to confirm that the approved amount decreased.

During the testing, I observed Transfer and Approval events in the Remix logs, showing that the contract is functioning according to the ERC-20 standard.

Overall, I successfully created, deployed, and interacted with my own ERC-20 token, and learned how token balances, allowances, and smart contract functions work on the Ethereum blockchain.
