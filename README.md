# DoubleMapping.sol
DoubleMapping.sol
pragma solidity ^0.8.20;
contract DoubleMapping {
    mapping(address => mapping(uint => uint)) public data;

    function set(uint key, uint value) public {
        data[msg.sender][key] = value;
    }
}
