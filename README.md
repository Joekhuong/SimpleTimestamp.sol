# SimpleTimestamp.sol
Remix - Deploy Contract On Base Network SimpleTimestamp.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleTimestamp {
    uint public last;

    function update() public {
        last = block.timestamp;
    }
}
