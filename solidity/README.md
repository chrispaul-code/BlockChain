# Solidity Basics – Notes & Summary  

This document summarizes the fundamental concepts of Solidity, focusing on variables, data types, functions, visibility, transactions, scope, arrays, and structs.  

---

## 🟢 Solidity Types  

### Commonly used types
- **bool** → Boolean, `true` or `false`  
- **uint / uint256** → Unsigned integer (only positive numbers, default = 0)  
- **int / int256** → Signed integer (positive or negative, default = 0)  
- **string** → Text data, stored dynamically as bytes  
- **address** → 20-byte Ethereum address (e.g., MetaMask account)  
- **bytes** → Dynamic array of raw bytes (low-level data)  
- **bytes32** → Fixed-size array of 32 bytes  

📌 **Important:**  
- `uint` is shorthand for `uint256`.  
- Always try to be explicit with sizes (e.g., `uint256`, `bytes32`).  
- Every uninitialized variable has a **default value** (`0` for numbers, `false` for bools, empty for string/bytes).  

---

## 🟢 Variables
Variables are placeholders for values in the blockchain.  

Example:
```solidity
bool hasFavoriteNumber = true;
uint256 favoriteNumber = 88;
string favoriteText = "eighty-eight";
int256 favoriteInt = -88;
address myAddress = 0x123...;
bytes32 favoriteBytes = "cat";

// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

contract Animals {
    struct Animal {
        string name;
        uint age;
        bool isMammal;
    }

    // Dynamic array of animals
    Animal[] public animals;

    // Constructor with 3 animals
    constructor() {
        animals.push(Animal("Dog", 5, true));
        animals.push(Animal("Eagle", 3, false));
        animals.push(Animal("Cat", 2, true));
    }

    // Add user-defined animals
    function addAnimal(string memory _name, uint _age, bool _isMammal) public {
        animals.push(Animal(_name, _age, _isMammal));
    }

    function getAnimal(uint index) public view returns (string memory, uint, bool) {
        require(index < animals.length, "Index out of range");
        Animal memory a = animals[index];
        return (a.name, a.age, a.isMammal);
    }

    function getAnimalCount() public view returns (uint) {
        return animals.length;
    }
}

