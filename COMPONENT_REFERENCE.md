# Election DApp - Component Reference Guide

## Overview

This reference guide provides detailed documentation for all components, modules, and interfaces in the Election DApp. Each component is documented with its purpose, interface, usage examples, and customization options.

## Table of Contents

1. [Smart Contract Components](#smart-contract-components)
2. [Frontend JavaScript Modules](#frontend-javascript-modules)
3. [UI Components](#ui-components)
4. [Utility Functions](#utility-functions)
5. [Event Handlers](#event-handlers)
6. [Data Models](#data-models)

## Smart Contract Components

### Election Contract

**File**: `contracts/Election.sol`  
**Purpose**: Core voting logic and state management  
**Inheritance**: None  
**Dependencies**: None

#### Constructor
```solidity
constructor() public
```
**Description**: Initializes the contract with two default candidates  
**Parameters**: None  
**Side Effects**: 
- Sets `candidatesCount` to 2
- Creates "Candidate 1" and "Candidate 2"

**Usage Example**:
```javascript
// Contract is automatically deployed via migration
const election = await Election.deployed();
```

#### State Variables

##### `voters`
```solidity
mapping(address => bool) public voters;
```
**Type**: Public mapping  
**Purpose**: Track voting status of addresses  
**Key**: Ethereum address  
**Value**: Boolean indicating if address has voted

**Usage**:
```javascript
// Check voting status
const hasVoted = await election.voters("0x123...");
console.log("Has voted:", hasVoted);
```

##### `candidates`
```solidity
mapping(uint256 => Candidate) public candidates;
```
**Type**: Public mapping  
**Purpose**: Store candidate information  
**Key**: Candidate ID (uint256)  
**Value**: Candidate struct

**Usage**:
```javascript
// Get candidate by ID
const candidate = await election.candidates(1);
const candidateData = {
    id: candidate[0].toNumber(),
    name: candidate[1],
    voteCount: candidate[2].toNumber()
};
```

##### `candidatesCount`
```solidity
uint256 public candidatesCount;
```
**Type**: Public uint256  
**Purpose**: Total number of candidates  
**Range**: 0 to max uint256

**Usage**:
```javascript
// Get total candidate count
const count = await election.candidatesCount();
for (let i = 1; i <= count; i++) {
    // Process each candidate
}
```

#### Functions

##### `vote(uint256 _candidateId)`
```solidity
function vote(uint256 _candidateId) public
```
**Access**: Public  
**Modifiers**: None  
**Parameters**:
- `_candidateId`: ID of candidate to vote for (1-based)

**Requirements**:
- Caller must not have voted (`!voters[msg.sender]`)
- Candidate ID must be valid (`_candidateId > 0 && _candidateId <= candidatesCount`)

**Effects**:
- Marks caller as voted
- Increments candidate vote count
- Emits `votedEvent`

**Gas Cost**: ~50,000-70,000 gas

**Usage**:
```javascript
// Cast vote
try {
    const result = await election.vote(1, {
        from: userAccount,
        gas: 100000
    });
    console.log("Vote successful:", result.tx);
} catch (error) {
    if (error.message.includes("revert")) {
        console.log("Vote failed - check requirements");
    }
}
```

##### `addCandidate(string memory _name)` (Private)
```solidity
function addCandidate(string memory _name) private
```
**Access**: Private  
**Purpose**: Internal function to add candidates  
**Parameters**:
- `_name`: Name of the candidate

**Note**: This function is only called during contract construction and cannot be accessed externally.

#### Events

##### `votedEvent`
```solidity
event votedEvent(uint256 indexed _candidateId);
```
**Purpose**: Notify when a vote is cast  
**Parameters**:
- `_candidateId` (indexed): ID of candidate that received vote

**Usage**:
```javascript
// Listen for votes
election.votedEvent({}, { fromBlock: 0, toBlock: 'latest' })
    .watch((error, event) => {
        if (!error) {
            console.log("Vote cast for candidate:", event.args._candidateId.toNumber());
        }
    });
```

#### Data Structures

##### `Candidate` Struct
```solidity
struct Candidate {
    uint256 id;
    string name;
    uint256 voteCount;
}
```
**Purpose**: Store candidate information  
**Fields**:
- `id`: Unique identifier (matches mapping key)
- `name`: Display name for UI
- `voteCount`: Current vote total

**Memory Layout**: 
- `id`: 32 bytes
- `name`: Variable length (32+ bytes)
- `voteCount`: 32 bytes

## Frontend JavaScript Modules

### App Module

**File**: `src/js/app.js`  
**Type**: Global object  
**Purpose**: Main application controller

#### Properties

##### `web3Provider`
**Type**: `Object | null`  
**Default**: `null`  
**Purpose**: Web3 provider instance

**Usage**:
```javascript
// Access current provider
if (App.web3Provider) {
    console.log("Provider ready");
}

// Set custom provider
App.web3Provider = new Web3.providers.HttpProvider('http://localhost:8545');
```

##### `contracts`
**Type**: `Object`  
**Default**: `{}`  
**Purpose**: Store Truffle contract instances

**Structure**:
```javascript
{
    Election: TruffleContract // Election contract instance
}
```

**Usage**:
```javascript
// Access contract
const election = App.contracts.Election;

// Check if contract loaded
if (App.contracts.Election) {
    const instance = await App.contracts.Election.deployed();
}
```

##### `account`
**Type**: `String`  
**Default**: `'0x0'`  
**Purpose**: Current user's Ethereum address

**Format**: 40-character hexadecimal string prefixed with '0x'

**Usage**:
```javascript
// Check current account
console.log("Current account:", App.account);

// Use in transactions
const result = await contract.vote(1, { from: App.account });
```

##### `hasVoted`
**Type**: `Boolean`  
**Default**: `false`  
**Purpose**: Cache user's voting status

**Note**: This is a local cache. Always verify with contract for authoritative data.

#### Methods

##### `init()`
**Signature**: `function()`  
**Returns**: `Promise<void>`  
**Purpose**: Initialize the application

**Flow**:
1. Calls `initWeb3()`
2. Returns promise chain

**Usage**:
```javascript
// Standard initialization
App.init().then(() => {
    console.log("App ready");
}).catch(error => {
    console.error("Init failed:", error);
});

// With async/await
try {
    await App.init();
    console.log("App ready");
} catch (error) {
    console.error("Init failed:", error);
}
```

##### `initWeb3()`
**Signature**: `function()`  
**Returns**: `Promise<void>`  
**Purpose**: Initialize Web3 provider

**Detection Logic**:
1. Check for existing `web3` (legacy)
2. Check for `window.ethereum` (modern)
3. Fall back to local provider

**Side Effects**:
- Sets `App.web3Provider`
- Creates global `web3` instance
- Shows MetaMask installation prompt if needed

**Usage**:
```javascript
// Manual Web3 initialization
App.initWeb3().then(() => {
    console.log("Web3 ready");
});

// Check provider type
App.initWeb3().then(() => {
    if (App.web3Provider.isMetaMask) {
        console.log("Using MetaMask");
    }
});
```

##### `initContract()`
**Signature**: `function()`  
**Returns**: `Promise<void>`  
**Purpose**: Load and configure smart contract

**Process**:
1. Fetch contract ABI from `Election.json`
2. Create Truffle contract instance
3. Set provider
4. Start event listeners
5. Render initial UI

**Dependencies**: 
- `Election.json` must be accessible
- Web3 provider must be initialized

**Usage**:
```javascript
// Manual contract initialization
App.initContract().then(() => {
    console.log("Contract ready");
    // Contract available at App.contracts.Election
});
```

##### `listenForEvents()`
**Signature**: `function()`  
**Returns**: `void`  
**Purpose**: Set up blockchain event listeners

**Events Watched**:
- `votedEvent`: Vote cast notifications

**Configuration**:
- `fromBlock`: 0 (all historical events)
- `toBlock`: 'latest' (continue watching)

**Side Effects**:
- Calls `App.render()` on new events
- Logs events to console

**Usage**:
```javascript
// Start event listening
App.listenForEvents();

// Custom event handling
App.contracts.Election.deployed().then(instance => {
    instance.votedEvent({}, { fromBlock: 'latest' })
        .watch((error, event) => {
            // Custom handling
        });
});
```

##### `render()`
**Signature**: `async function()`  
**Returns**: `Promise<void>`  
**Purpose**: Update UI with current blockchain state

**Process**:
1. Show loading indicator
2. Request MetaMask account access
3. Load account information
4. Fetch candidate data
5. Update results table
6. Update voting form
7. Check voting status
8. Hide loading indicator

**Side Effects**:
- Updates DOM elements
- Modifies form visibility
- Updates account display

**Error Handling**:
- Catches and logs errors
- Continues execution on non-critical failures

**Usage**:
```javascript
// Refresh UI
await App.render();

// Render after transaction
App.castVote().then(() => {
    return App.render(); // Refresh with new data
});
```

##### `castVote()`
**Signature**: `function()`  
**Returns**: `void`  
**Purpose**: Submit vote transaction

**Process**:
1. Read selected candidate ID from form
2. Call contract vote function
3. Show loading state during transaction
4. Handle success/failure

**User Feedback**:
- Shows loader during transaction
- Hides form content
- Relies on event listener for completion

**Error Handling**:
- Logs errors to console
- Does not show user-friendly error messages

**Usage**:
```javascript
// Programmatic vote
document.getElementById('candidatesSelect').value = '1';
App.castVote();

// Enhanced with error handling
function enhancedVote() {
    try {
        App.castVote();
    } catch (error) {
        console.error("Vote failed:", error);
        alert("Voting failed. Please try again.");
    }
}
```

## UI Components

### Main Container

**Element**: `<div class="container">`  
**Purpose**: Bootstrap layout container  
**Styling**: Fixed width (650px)

**Structure**:
```html
<div class="container" style="width: 650px;">
    <div class="row">
        <div class="col-lg-12">
            <!-- Content -->
        </div>
    </div>
</div>
```

**Customization**:
```css
/* Responsive width */
.container {
    max-width: 650px;
    width: 100%;
}

/* Mobile optimization */
@media (max-width: 768px) {
    .container {
        width: 95%;
        padding: 0 10px;
    }
}
```

### Loading Component

**Element**: `<div id="loader">`  
**Purpose**: Loading state indicator  
**Default State**: Visible

**Structure**:
```html
<div id="loader">
    <p class="text-center">Loading...</p>
</div>
```

**JavaScript Control**:
```javascript
// Show loading
$('#loader').show();
$('#content').hide();

// Hide loading
$('#loader').hide();
$('#content').show();
```

**Customization**:
```html
<!-- Spinner loader -->
<div id="loader">
    <div class="text-center">
        <div class="spinner-border" role="status">
            <span class="sr-only">Loading...</span>
        </div>
        <p>Loading election data...</p>
    </div>
</div>
```

### Results Table Component

**Element**: `<table class="table">`  
**Purpose**: Display election results  
**ID**: `candidatesResults` (tbody)

**Structure**:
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
        <!-- Dynamic content -->
    </tbody>
</table>
```

**Dynamic Content**:
```javascript
// Add candidate row
const candidateTemplate = `
    <tr>
        <th>${id}</th>
        <td>${name}</td>
        <td>${voteCount}</td>
    </tr>
`;
$('#candidatesResults').append(candidateTemplate);
```

**Styling Options**:
```css
/* Striped rows */
.table-striped tbody tr:nth-of-type(odd) {
    background-color: rgba(0,0,0,.05);
}

/* Hover effects */
.table-hover tbody tr:hover {
    background-color: rgba(0,0,0,.075);
}
```

### Voting Form Component

**Element**: `<form>`  
**Purpose**: Candidate selection and voting  
**Submit Handler**: `App.castVote()`

**Structure**:
```html
<form onSubmit="App.castVote(); return false;">
    <div class="form-group">
        <label for="candidatesSelect">Select Candidate</label>
        <select class="form-control" id="candidatesSelect">
            <!-- Dynamic options -->
        </select>
    </div>
    <button type="submit" class="btn btn-primary">Vote</button>
    <hr />
</form>
```

**Dynamic Options**:
```javascript
// Add candidate option
const candidateOption = `<option value="${id}">${name}</option>`;
$('#candidatesSelect').append(candidateOption);
```

**Form States**:
```javascript
// Disable form (user already voted)
$('form').hide();

// Enable form
$('form').show();

// Disable during transaction
$('button[type="submit"]').prop('disabled', true);
```

**Validation**:
```javascript
// Client-side validation
function validateForm() {
    const selectedCandidate = $('#candidatesSelect').val();
    if (!selectedCandidate) {
        alert('Please select a candidate');
        return false;
    }
    return true;
}

// Enhanced submit handler
$('form').on('submit', function(e) {
    e.preventDefault();
    if (validateForm()) {
        App.castVote();
    }
});
```

### Account Display Component

**Element**: `<p id="accountAddress">`  
**Purpose**: Show current user's Ethereum address  
**Styling**: Center-aligned text

**Structure**:
```html
<p id="accountAddress" class="text-center"></p>
```

**Content Updates**:
```javascript
// Display account
$('#accountAddress').html('Your Account: ' + App.account);

// Truncated display
const truncatedAccount = App.account.substring(0, 6) + '...' + App.account.substring(38);
$('#accountAddress').html('Your Account: ' + truncatedAccount);
```

**Styling Options**:
```css
/* Account styling */
#accountAddress {
    font-family: monospace;
    font-size: 0.9em;
    color: #6c757d;
    word-break: break-all;
}

/* Mobile responsive */
@media (max-width: 768px) {
    #accountAddress {
        font-size: 0.8em;
        padding: 10px;
    }
}
```

## Utility Functions

### jQuery Integration

**Purpose**: DOM manipulation and AJAX requests  
**Version**: 1.12.4 (from CDN)

**Common Patterns**:
```javascript
// Element selection
const loader = $('#loader');
const content = $('#content');

// Event handling
$(window).load(function() {
    App.init();
});

// AJAX requests
$.getJSON('Election.json', function(election) {
    // Process contract ABI
});
```

### Web3 Utilities

**Purpose**: Blockchain interaction helpers

#### Number Conversion
```javascript
// BigNumber to regular number
const count = candidateCountBN.toNumber();

// Wei conversion
const ethAmount = web3.utils.fromWei(weiAmount, 'ether');
const weiAmount = web3.utils.toWei(ethAmount, 'ether');
```

#### Address Validation
```javascript
function isValidAddress(address) {
    return web3.utils.isAddress(address);
}

function checksumAddress(address) {
    return web3.utils.toChecksumAddress(address);
}
```

#### Gas Estimation
```javascript
async function estimateGas(contractMethod, params, options) {
    try {
        const gasEstimate = await contractMethod.estimateGas(...params, options);
        return gasEstimate;
    } catch (error) {
        console.error('Gas estimation failed:', error);
        return 200000; // Default fallback
    }
}
```

## Event Handlers

### Window Load Handler

**Purpose**: Application initialization  
**Trigger**: Page fully loaded

```javascript
$(function() {
    $(window).load(function() {
        App.init();
    });
});
```

**Alternative Patterns**:
```javascript
// Document ready (faster)
$(document).ready(function() {
    App.init();
});

// Modern syntax
document.addEventListener('DOMContentLoaded', function() {
    App.init();
});
```

### Form Submit Handler

**Purpose**: Vote submission  
**Trigger**: Form submission

```javascript
// Inline handler
<form onSubmit="App.castVote(); return false;">

// jQuery handler
$('form').on('submit', function(e) {
    e.preventDefault();
    App.castVote();
});
```

### Blockchain Event Handlers

**Purpose**: Real-time updates from smart contract

```javascript
// Vote event handler
instance.votedEvent({}, { fromBlock: 0, toBlock: 'latest' })
    .watch(function(error, event) {
        console.log('event triggered', event);
        App.render(); // Refresh UI
    });
```

**Enhanced Event Handling**:
```javascript
function setupEnhancedEventListeners() {
    App.contracts.Election.deployed().then(instance => {
        // Vote events
        instance.votedEvent({})
            .watch({
                fromBlock: 'latest'
            })
            .on('data', function(event) {
                console.log('New vote:', event.args._candidateId.toNumber());
                showNotification('Vote cast!', 'success');
                App.render();
            })
            .on('error', function(error) {
                console.error('Event error:', error);
            });
    });
}
```

## Data Models

### Candidate Model

**Source**: Smart contract struct  
**JavaScript Representation**:

```javascript
class Candidate {
    constructor(id, name, voteCount) {
        this.id = parseInt(id);
        this.name = name;
        this.voteCount = parseInt(voteCount);
    }
    
    static fromContract(contractData) {
        return new Candidate(
            contractData[0].toNumber(),
            contractData[1],
            contractData[2].toNumber()
        );
    }
    
    getVotePercentage(totalVotes) {
        if (totalVotes === 0) return 0;
        return (this.voteCount / totalVotes * 100).toFixed(1);
    }
}
```

**Usage**:
```javascript
// Create from contract data
const rawCandidate = await election.candidates(1);
const candidate = Candidate.fromContract(rawCandidate);

// Use model methods
console.log(`${candidate.name}: ${candidate.getVotePercentage(totalVotes)}%`);
```

### Election Results Model

**Purpose**: Aggregate election data

```javascript
class ElectionResults {
    constructor() {
        this.candidates = [];
        this.totalVotes = 0;
        this.isActive = true;
    }
    
    addCandidate(candidate) {
        this.candidates.push(candidate);
        this.totalVotes += candidate.voteCount;
    }
    
    getWinner() {
        if (this.candidates.length === 0) return null;
        return this.candidates.reduce((winner, current) => 
            current.voteCount > winner.voteCount ? current : winner
        );
    }
    
    isTied() {
        if (this.candidates.length < 2) return false;
        const maxVotes = Math.max(...this.candidates.map(c => c.voteCount));
        return this.candidates.filter(c => c.voteCount === maxVotes).length > 1;
    }
}
```

**Usage**:
```javascript
// Build results
const results = new ElectionResults();
for (let i = 1; i <= candidateCount; i++) {
    const rawCandidate = await election.candidates(i);
    const candidate = Candidate.fromContract(rawCandidate);
    results.addCandidate(candidate);
}

// Analyze results
const winner = results.getWinner();
if (results.isTied()) {
    console.log('Election is tied!');
} else if (winner) {
    console.log(`Winner: ${winner.name} with ${winner.voteCount} votes`);
}
```

This component reference provides detailed documentation for every part of the Election DApp, enabling developers to understand, use, and extend each component effectively.