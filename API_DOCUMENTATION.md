# Election DApp - API Documentation

## Table of Contents
1. [Smart Contract API](#smart-contract-api)
2. [Frontend JavaScript API](#frontend-javascript-api)
3. [UI Components](#ui-components)
4. [Integration Examples](#integration-examples)
5. [Testing API](#testing-api)
6. [Configuration](#configuration)

## Smart Contract API

### Contract: Election

The `Election` smart contract provides a secure voting system on the Ethereum blockchain.

#### Contract Address
- Development Network: Deployed via Truffle migration to local Ganache

#### Public State Variables

##### `voters`
```solidity
mapping(address => bool) public voters;
```
**Description**: Tracks whether an address has already voted  
**Type**: `mapping(address => bool)`  
**Access**: Public read-only  
**Returns**: `true` if the address has voted, `false` otherwise

**Example Usage**:
```javascript
// Check if current account has voted
const hasVoted = await electionInstance.voters(web3.eth.accounts[0]);
console.log("Has voted:", hasVoted);
```

##### `candidates`
```solidity
mapping(uint256 => Candidate) public candidates;
```
**Description**: Stores candidate information by ID  
**Type**: `mapping(uint256 => Candidate)`  
**Access**: Public read-only  
**Returns**: Candidate struct with `(id, name, voteCount)`

**Example Usage**:
```javascript
// Get candidate by ID
const candidate = await electionInstance.candidates(1);
console.log("Candidate:", {
  id: candidate[0].toNumber(),
  name: candidate[1],
  voteCount: candidate[2].toNumber()
});
```

##### `candidatesCount`
```solidity
uint256 public candidatesCount;
```
**Description**: Total number of candidates in the election  
**Type**: `uint256`  
**Access**: Public read-only  
**Returns**: Number of candidates

**Example Usage**:
```javascript
// Get total number of candidates
const count = await electionInstance.candidatesCount();
console.log("Total candidates:", count.toNumber());
```

#### Public Functions

##### `vote(uint256 _candidateId)`
```solidity
function vote(uint256 _candidateId) public
```
**Description**: Cast a vote for a specific candidate  
**Parameters**:
- `_candidateId` (uint256): The ID of the candidate to vote for

**Requirements**:
- Caller must not have voted before
- Candidate ID must be valid (between 1 and candidatesCount)

**Events Emitted**:
- `votedEvent(uint256 indexed _candidateId)`

**Example Usage**:
```javascript
// Cast vote for candidate 1
try {
  const result = await electionInstance.vote(1, { from: userAccount });
  console.log("Vote cast successfully:", result.tx);
} catch (error) {
  console.error("Vote failed:", error.message);
}
```

#### Events

##### `votedEvent`
```solidity
event votedEvent(uint256 indexed _candidateId);
```
**Description**: Emitted when a vote is successfully cast  
**Parameters**:
- `_candidateId` (uint256, indexed): ID of the candidate that received the vote

**Example Usage**:
```javascript
// Listen for vote events
electionInstance.votedEvent({}, { fromBlock: 0, toBlock: 'latest' })
  .watch((error, event) => {
    if (!error) {
      console.log("Vote cast for candidate:", event.args._candidateId.toNumber());
    }
  });
```

#### Data Structures

##### `Candidate`
```solidity
struct Candidate {
    uint256 id;
    string name;
    uint256 voteCount;
}
```
**Description**: Represents a candidate in the election  
**Fields**:
- `id`: Unique identifier for the candidate
- `name`: Display name of the candidate
- `voteCount`: Current number of votes received

## Frontend JavaScript API

### App Object

The main application object that handles Web3 integration and user interface.

#### Properties

##### `web3Provider`
**Type**: `Object`  
**Description**: Web3 provider instance for blockchain connection  
**Default**: `null`

##### `contracts`
**Type**: `Object`  
**Description**: Container for Truffle contract instances  
**Default**: `{}`

##### `account`
**Type**: `String`  
**Description**: Current user's Ethereum account address  
**Default**: `'0x0'`

##### `hasVoted`
**Type**: `Boolean`  
**Description**: Whether the current user has voted  
**Default**: `false`

#### Methods

##### `init()`
```javascript
init: function()
```
**Description**: Initialize the application  
**Returns**: Promise that resolves when initialization is complete  
**Side Effects**: Calls `initWeb3()`

**Example Usage**:
```javascript
App.init().then(() => {
  console.log("App initialized");
});
```

##### `initWeb3()`
```javascript
initWeb3: function()
```
**Description**: Initialize Web3 provider and detect MetaMask  
**Returns**: Promise that resolves when Web3 is ready  
**Side Effects**: 
- Sets `App.web3Provider`
- Shows alert if MetaMask not detected
- Calls `initContract()`

**Example Usage**:
```javascript
// Web3 initialization is automatic, but can be called manually
App.initWeb3();
```

##### `initContract()`
```javascript
initContract: function()
```
**Description**: Load and initialize the Election contract  
**Returns**: Promise that resolves when contract is loaded  
**Side Effects**:
- Loads contract ABI from Election.json
- Sets up contract provider
- Calls `listenForEvents()` and `render()`

##### `listenForEvents()`
```javascript
listenForEvents: function()
```
**Description**: Set up event listeners for contract events  
**Side Effects**: Watches for `votedEvent` and triggers UI updates

**Example Usage**:
```javascript
// Event listening is automatic, but can be set up manually
App.listenForEvents();
```

##### `render()`
```javascript
render: async () => {}
```
**Description**: Render the user interface with current data  
**Returns**: Promise that resolves when rendering is complete  
**Side Effects**:
- Shows/hides loader
- Updates candidate list
- Updates account display
- Checks voting status

**Example Usage**:
```javascript
// Refresh the UI
await App.render();
```

##### `castVote()`
```javascript
castVote: function()
```
**Description**: Cast a vote for the selected candidate  
**Side Effects**:
- Reads selected candidate from form
- Calls contract vote function
- Shows loader during transaction

**Example Usage**:
```javascript
// Vote casting is triggered by form submission
App.castVote();
```

## UI Components

### HTML Structure

#### Main Container
```html
<div class="container" style="width: 650px;">
```
**Description**: Bootstrap container for the entire application  
**Styling**: Fixed width of 650px, centered layout

#### Results Table
```html
<table class="table">
  <thead>
    <tr>
      <th scope="col">#</th>
      <th scope="col">Name</th>
      <th scope="col">Votes</th>
    </tr>
  </thead>
  <tbody id="candidatesResults">
  </tbody>
</table>
```
**Description**: Displays current election results  
**Dynamic Content**: Populated by JavaScript with candidate data

#### Voting Form
```html
<form onSubmit="App.castVote(); return false;">
  <div class="form-group">
    <label for="candidatesSelect">Select Candidate</label>
    <select class="form-control" id="candidatesSelect">
    </select>
  </div>
  <button type="submit" class="btn btn-primary">Vote</button>
</form>
```
**Description**: Allows users to select and vote for candidates  
**Behavior**: Hidden if user has already voted

#### Account Display
```html
<p id="accountAddress" class="text-center"></p>
```
**Description**: Shows the current user's Ethereum account address

### CSS Classes

#### Bootstrap Classes Used
- `container`: Main layout container
- `row` / `col-lg-12`: Grid system
- `table`: Styled data table
- `form-group` / `form-control`: Form styling
- `btn btn-primary`: Primary action button
- `text-center`: Center-aligned text

## Integration Examples

### Complete Voting Flow

```javascript
// 1. Initialize the application
$(window).load(function() {
  App.init();
});

// 2. Check if user can vote
App.contracts.Election.deployed()
  .then(instance => instance.voters(userAccount))
  .then(hasVoted => {
    if (hasVoted) {
      console.log("User has already voted");
      return;
    }
    
    // 3. Get available candidates
    return App.contracts.Election.deployed();
  })
  .then(instance => {
    return instance.candidatesCount();
  })
  .then(count => {
    console.log(`${count} candidates available`);
    
    // 4. Cast vote for candidate 1
    return App.contracts.Election.deployed()
      .then(instance => instance.vote(1, { from: userAccount }));
  })
  .then(result => {
    console.log("Vote cast successfully:", result.tx);
  })
  .catch(error => {
    console.error("Voting failed:", error);
  });
```

### Reading Election Data

```javascript
async function getElectionResults() {
  try {
    const instance = await App.contracts.Election.deployed();
    const candidateCount = await instance.candidatesCount();
    
    const results = [];
    for (let i = 1; i <= candidateCount; i++) {
      const candidate = await instance.candidates(i);
      results.push({
        id: candidate[0].toNumber(),
        name: candidate[1],
        voteCount: candidate[2].toNumber()
      });
    }
    
    return results;
  } catch (error) {
    console.error("Failed to get results:", error);
    return [];
  }
}

// Usage
getElectionResults().then(results => {
  console.log("Current election results:", results);
});
```

### Event Monitoring

```javascript
function monitorVoting() {
  App.contracts.Election.deployed()
    .then(instance => {
      // Watch for new votes
      const event = instance.votedEvent({}, {
        fromBlock: 'latest'
      });
      
      event.watch((error, result) => {
        if (!error) {
          console.log("New vote cast:", {
            candidateId: result.args._candidateId.toNumber(),
            voter: result.address,
            blockNumber: result.blockNumber
          });
          
          // Update UI
          App.render();
        }
      });
    });
}
```

## Testing API

### Test Structure

The test suite uses Truffle's testing framework with Mocha and Chai assertions.

#### Test Contract Instance
```javascript
var Election = artifacts.require("./Election.sol");
```

#### Available Test Accounts
```javascript
contract("Election", function(accounts) {
  // accounts[0] - Default account
  // accounts[1] - Second test account
  // ... up to accounts[9]
});
```

### Test Functions

#### Initialization Tests
```javascript
// Test candidate count
it("initializes with two candidates", function() {
  return Election.deployed()
    .then(instance => instance.candidatesCount())
    .then(count => assert.equal(count, 2));
});

// Test candidate data
it("initializes candidates with correct values", function() {
  return Election.deployed()
    .then(instance => instance.candidates(1))
    .then(candidate => {
      assert.equal(candidate[0], 1, "correct id");
      assert.equal(candidate[1], "Candidate 1", "correct name");
      assert.equal(candidate[2], 0, "correct vote count");
    });
});
```

#### Voting Tests
```javascript
// Test successful voting
it("allows a voter to cast a vote", function() {
  return Election.deployed()
    .then(instance => instance.vote(1, { from: accounts[0] }))
    .then(receipt => {
      assert.equal(receipt.logs[0].event, "votedEvent");
      assert.equal(receipt.logs[0].args._candidateId, 1);
    });
});

// Test invalid candidate
it("throws exception for invalid candidates", function() {
  return Election.deployed()
    .then(instance => instance.vote(99, { from: accounts[1] }))
    .then(assert.fail)
    .catch(error => {
      assert(error.message.indexOf('revert') >= 0);
    });
});

// Test double voting prevention
it("throws exception for double voting", function() {
  return Election.deployed()
    .then(instance => {
      // First vote
      return instance.vote(2, { from: accounts[1] });
    })
    .then(() => {
      // Attempt second vote
      return Election.deployed()
        .then(instance => instance.vote(2, { from: accounts[1] }));
    })
    .then(assert.fail)
    .catch(error => {
      assert(error.message.indexOf('revert') >= 0);
    });
});
```

### Running Tests

```bash
# Run all tests
truffle test

# Run specific test file
truffle test ./test/election.js

# Run tests with verbose output
truffle test --verbose
```

## Configuration

### Network Configuration

#### Development Network (Ganache)
```javascript
networks: {
  development: {
    host: "127.0.0.1",
    port: 7545,
    network_id: "*"
  }
}
```

#### Development Server
```javascript
// Browser sync configuration
{
  "port": 3000,
  "server": "./src"
}
```

### Environment Setup

#### Required Dependencies
- Node.js and NPM
- Truffle Framework
- Ganache CLI or GUI
- MetaMask Browser Extension

#### Installation Steps
```bash
# Install dependencies
npm install

# Compile contracts
truffle compile

# Deploy to local network
truffle migrate --reset

# Start development server
npm run dev
```

### MetaMask Configuration

1. **Connect to Local Network**
   - Network Name: Local Ganache
   - RPC URL: http://127.0.0.1:7545
   - Chain ID: 1337 (or as shown in Ganache)

2. **Import Test Account**
   - Copy private key from Ganache
   - Import into MetaMask

3. **Usage**
   - Ensure MetaMask is unlocked
   - Select the correct network
   - Confirm transactions when prompted

### Troubleshooting

#### Common Issues

1. **Contract Not Found**
   ```bash
   # Solution: Redeploy contracts
   truffle migrate --reset
   ```

2. **MetaMask Connection Issues**
   ```javascript
   // Ensure window.ethereum is available
   if (typeof window.ethereum !== 'undefined') {
     // MetaMask is installed
   }
   ```

3. **Transaction Failures**
   - Check account balance
   - Verify network connection
   - Ensure contract is deployed

#### Gas Estimation
```javascript
// Estimate gas for vote transaction
const gasEstimate = await electionInstance.vote.estimateGas(1, {
  from: userAccount
});
console.log("Estimated gas:", gasEstimate);
```

This documentation provides comprehensive coverage of all public APIs, functions, and components in the Election DApp. Each section includes detailed descriptions, parameters, return values, and practical examples to help developers integrate with and extend the application.