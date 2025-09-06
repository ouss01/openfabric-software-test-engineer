# AI Application Creation - Test Cases

## Test Module Overview

**Module**: AI Application Creation  
**Feature**: Core functionality for creating AI app instances on Openfabric testnet  
**Scope**: User interaction, blockchain transactions, infrastructure selection, and payment processing

## Test Assumptions

- Testing environment: Browser with Metamask connected
- Sufficient test OFN tokens available (100+ from faucet)
- Access to Openfabric marketplace
- Stable network connection
- Valid infrastructure options available

## Test Cases

### Positive Test Cases

#### TC-001: Successful AI App Instance Creation
**Test Case ID**: TC-001  
**Scenario Type**: Positive  
**Description**: Successful creation of an AI app instance with valid inputs

**Preconditions**:
- Metamask connected to testnet
- 100+ test OFN available in wallet
- Valid infrastructure options available
- User logged into marketplace

**Test Steps**:
1. Log in via Metamask
2. Navigate to Marketplace
3. Select an AI app (e.g., ArtfabricAI Bot)
4. Choose appropriate infrastructure
5. Confirm payment transaction
6. Wait for installation completion

**Expected Result**:
- Instance created successfully
- App becomes runnable with prompts
- Transaction confirmed on blockchain explorer
- Balance updated correctly

**Risk Assessment**: None

---

#### TC-002: Create Instance with Minimum Required OFN
**Test Case ID**: TC-002  
**Scenario Type**: Positive  
**Description**: Create instance using exactly the minimum required OFN tokens

**Preconditions**:
- Metamask connected to testnet
- Exactly the required OFN amount for selected app
- Valid infrastructure available

**Test Steps**:
1. Log in via Metamask
2. Navigate to Marketplace
3. Select an AI app
4. Choose infrastructure
5. Confirm payment with minimal funds
6. Wait for installation

**Expected Result**:
- Instance created successfully
- Balance updated to zero or near-zero
- Transaction processed correctly

**Risk Assessment**: 
- Overcharge or miscalculation of fees
- Insufficient gas fees for transaction

---

#### TC-006: Create and Rate/Review Instance
**Test Case ID**: TC-006  
**Scenario Type**: Positive  
**Description**: Create instance and submit rating/review post-creation

**Preconditions**:
- Instance from TC-001 exists and is functional
- User has completed app execution

**Test Steps**:
1. Run the created AI app
2. Submit rating (e.g., 4/5 stars)
3. Write review text (10-500 characters)
4. Submit review

**Expected Result**:
- Rating saved successfully
- Review visible in marketplace
- Review appears in app details

**Risk Assessment**: None

---

#### TC-008: Create Multiple Instances Concurrently
**Test Case ID**: TC-008  
**Scenario Type**: Edge Case  
**Description**: Create multiple instances simultaneously to test system load

**Preconditions**:
- Metamask connected to testnet
- Ample OFN tokens available (300+)
- Multiple AI apps available

**Test Steps**:
1. Log in via Metamask
2. Initiate 3+ AI app creations simultaneously
3. Process all payments
4. Monitor installation progress

**Expected Result**:
- All instances created successfully
- No conflicts or failures
- Performance remains stable
- All transactions confirmed

**Risk Assessment**:
- System overload causing delays
- Transaction failures due to concurrent processing

### Negative Test Cases

#### TC-003: Insufficient OFN Tokens
**Test Case ID**: TC-003  
**Scenario Type**: Negative  
**Description**: Attempt creation with insufficient OFN tokens

**Preconditions**:
- Metamask connected to testnet
- Less than required OFN for selected app
- Valid infrastructure available

**Test Steps**:
1. Log in via Metamask
2. Navigate to Marketplace
3. Select an AI app
4. Choose infrastructure
5. Proceed to payment step

**Expected Result**:
- Error message: "Insufficient funds"
- Transaction aborted
- No token deduction
- User redirected to add funds

**Risk Assessment**:
- Funds deducted despite insufficient balance
- Transaction partially processed

---

#### TC-004: Invalid Infrastructure Selection
**Test Case ID**: TC-004  
**Scenario Type**: Negative  
**Description**: Attempt creation with invalid or incompatible infrastructure

**Preconditions**:
- Metamask connected to testnet
- Sufficient OFN tokens available
- Invalid infrastructure option selected

**Test Steps**:
1. Log in via Metamask
2. Navigate to Marketplace
3. Select an AI app
4. Choose invalid/unavailable infrastructure
5. Attempt to proceed

**Expected Result**:
- Error message: "Invalid infrastructure"
- Process halted
- No payment attempted
- Clear error indication

**Risk Assessment**:
- System crash or partial creation
- Unclear error messaging

---

#### TC-005: Network Interruption During Installation
**Test Case ID**: TC-005  
**Scenario Type**: Negative  
**Description**: Network interruption during AI app installation process

**Preconditions**:
- Metamask connected to testnet
- Sufficient OFN tokens available
- Installation process initiated

**Test Steps**:
1. Start TC-001 process
2. Simulate network disconnect mid-installation
3. Wait 30 seconds
4. Restore network connection
5. Check installation status

**Expected Result**:
- Process pauses during disconnection
- Resumes on network restoration
- OR fails gracefully with retry option
- No partial charges applied

**Risk Assessment**:
- Instance stuck in limbo state
- Requires manual cleanup
- Partial charges applied

---

#### TC-007: Invalid Review Submission
**Test Case ID**: TC-007  
**Scenario Type**: Negative  
**Description**: Submit invalid review (empty text or excessive length)

**Preconditions**:
- AI app instance exists and is functional
- User attempting to submit review

**Test Steps**:
1. Run AI app
2. Attempt to submit empty review text
3. Attempt to submit review exceeding 500 characters
4. Submit review with special characters only

**Expected Result**:
- Validation error: "Review must be between 10-500 characters"
- Review not saved
- Clear validation messaging
- User prompted to correct

**Risk Assessment**:
- Validation bypassed
- Spam reviews accepted
- System vulnerability exploited

## Test Execution Metrics

### Pass/Fail Criteria
- **Pass**: All expected results achieved, no unexpected behavior
- **Fail**: Any deviation from expected results or system errors

### Performance Benchmarks
- **Transaction Confirmation**: < 30 seconds
- **Installation Time**: < 2 minutes
- **Page Load Time**: < 5 seconds
- **Error Response Time**: < 3 seconds

### Test Data Requirements
- **Test Accounts**: Multiple Metamask accounts with varying OFN balances
- **Test Apps**: Various AI applications (ArtfabricAI, MemefabricAI, etc.)
- **Infrastructure Options**: Different infrastructure configurations
- **Network Conditions**: Stable and unstable network scenarios

## Automation Considerations

These test cases can be automated using:
- **Selenium WebDriver**: For browser automation
- **Web3.py**: For blockchain interaction
- **Pytest**: For test framework
- **Allure**: For test reporting

## Risk Mitigation

1. **Test Environment Isolation**: Use dedicated testnet environment
2. **Data Backup**: Regular backup of test configurations
3. **Rollback Procedures**: Quick rollback for failed deployments
4. **Monitoring**: Real-time monitoring of test execution
5. **Documentation**: Comprehensive test documentation and results

## Conclusion

This comprehensive test suite covers the critical functionality of AI Application Creation, ensuring both positive user experiences and robust error handling. The test cases address security, performance, usability, and reliability concerns while providing clear pass/fail criteria for automated testing implementation.
