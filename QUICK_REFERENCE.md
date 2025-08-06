# Election DApp - Quick Reference

## Command Cheat Sheet

### Setup & Development
```bash
# Initial setup
npm install
npm install -g truffle ganache-cli

# Start blockchain
ganache-cli --port 7545

# Compile & deploy
truffle compile
truffle migrate --reset

# Run tests
truffle test

# Start dev server
npm run dev
```

### Contract Interaction

#### Read Operations
```javascript
// Get contract instance
const election = await App.contracts.Election.deployed();

// Check if user voted
const hasVoted = await election.voters(userAddress);

// Get candidate info
const candidate = await election.candidates(1);
const candidateData = {
    id: candidate[0].toNumber(),
    name: candidate[1],
    voteCount: candidate[2].toNumber()
};

// Get candidate count
const count = await election.candidatesCount();
```

#### Write Operations
```javascript
// Cast vote
await election.vote(candidateId, { 
    from: userAccount,
    gas: 100000 
});

// With error handling
try {
    const result = await election.vote(1, { from: App.account });
    console.log("Vote successful:", result.tx);
} catch (error) {
    console.error("Vote failed:", error.message);
}
```

#### Event Listening
```javascript
// Listen for votes
election.votedEvent({}, { fromBlock: 0, toBlock: 'latest' })
    .watch((error, event) => {
        if (!error) {
            console.log("Vote for candidate:", event.args._candidateId.toNumber());
        }
    });
```

## Frontend Patterns

### App Initialization
```javascript
// Standard init
App.init();

// With promise handling
App.init()
    .then(() => console.log("App ready"))
    .catch(error => console.error("Init failed:", error));
```

### UI Updates
```javascript
// Show loading
$('#loader').show();
$('#content').hide();

// Hide loading
$('#loader').hide();
$('#content').show();

// Update results table
$('#candidatesResults').empty();
const row = `<tr><th>${id}</th><td>${name}</td><td>${votes}</td></tr>`;
$('#candidatesResults').append(row);

// Update voting form
$('#candidatesSelect').empty();
const option = `<option value="${id}">${name}</option>`;
$('#candidatesSelect').append(option);
```

### Error Handling
```javascript
// Contract error patterns
if (error.message.includes('revert')) {
    // Transaction reverted
}
if (error.code === 4001) {
    // User rejected transaction
}

// Gas estimation
const gasEstimate = await contract.vote.estimateGas(1, { from: account });
```

## Common Debugging

### Check MetaMask Connection
```javascript
if (typeof window.ethereum !== 'undefined') {
    console.log('MetaMask detected');
} else {
    console.log('MetaMask not installed');
}
```

### Verify Contract Deployment
```javascript
// Check if contract exists
const code = await web3.eth.getCode(contractAddress);
if (code === '0x') {
    console.log('Contract not deployed');
}
```

### Network Verification
```javascript
// Check network ID
const networkId = await web3.eth.net.getId();
console.log('Network ID:', networkId);

// Check block number
const blockNumber = await web3.eth.getBlockNumber();
console.log('Current block:', blockNumber);
```

## Testing Snippets

### Basic Test Structure
```javascript
const Election = artifacts.require("./Election.sol");

contract("Election", accounts => {
    it("should initialize correctly", async () => {
        const instance = await Election.deployed();
        const count = await instance.candidatesCount();
        assert.equal(count.toNumber(), 2);
    });
    
    it("should allow voting", async () => {
        const instance = await Election.deployed();
        await instance.vote(1, { from: accounts[0] });
        const hasVoted = await instance.voters(accounts[0]);
        assert.isTrue(hasVoted);
    });
});
```

## Configuration Templates

### Truffle Config
```javascript
module.exports = {
    networks: {
        development: {
            host: "127.0.0.1",
            port: 7545,
            network_id: "*",
            gas: 6721975,
            gasPrice: 20000000000
        }
    },
    compilers: {
        solc: {
            version: "0.8.12"
        }
    }
};
```

### Package.json Scripts
```json
{
    "scripts": {
        "dev": "lite-server",
        "test": "truffle test",
        "compile": "truffle compile",
        "migrate": "truffle migrate --reset"
    }
}
```

## Common Issues & Solutions

| Issue | Solution |
|-------|----------|
| Contract not found | `truffle migrate --reset` |
| MetaMask not connecting | Refresh page, check network |
| Gas estimation failed | Check contract logic, increase gas |
| Transaction reverted | Verify requirements (voted status, valid candidate) |
| Events not firing | Check event listener setup, block range |

## Gas Costs Reference

| Operation | Estimated Gas |
|-----------|---------------|
| Deploy Election | ~500,000 |
| Cast vote | ~50,000-70,000 |
| Read candidate | ~5,000 |
| Check voting status | ~5,000 |

## Useful Addresses

| Network | RPC URL | Chain ID |
|---------|---------|----------|
| Ganache | http://127.0.0.1:7545 | 1337 |
| Ganache GUI | http://127.0.0.1:7545 | 5777 |
| Ropsten | https://ropsten.infura.io/v3/KEY | 3 |
| Goerli | https://goerli.infura.io/v3/KEY | 5 |

## Security Checklist

- [ ] Input validation in contract functions
- [ ] Reentrancy protection if needed
- [ ] Access control modifiers
- [ ] Event emission for state changes
- [ ] Gas limit considerations
- [ ] Error handling in frontend
- [ ] User feedback for transactions
- [ ] Network verification

## Performance Tips

- Cache contract instances
- Use appropriate gas limits
- Implement loading states
- Handle async operations properly
- Use indexed event parameters
- Optimize DOM updates
- Implement proper error boundaries