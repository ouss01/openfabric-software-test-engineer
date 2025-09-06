# Openfabric Testnet Automation

## Overview

This directory contains automation scripts for testing the Openfabric testnet platform, specifically focusing on the faucet functionality and token distribution testing.

## Files

- `faucet-automation.py` - Main automation script for faucet testing
- `requirements.txt` - Python dependencies
- `README.md` - This documentation

## Setup Instructions

### Prerequisites

1. **Python 3.8+** installed on your system
2. **Chrome Browser** installed
3. **ChromeDriver** (automatically managed by the script)
4. **Metamask Extension** installed in Chrome

### Installation

1. Clone the repository
2. Navigate to the automation directory:
   ```bash
   cd 04-automation
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Ensure Chrome browser is installed and accessible

### Configuration

The script uses default configurations that should work for most testnet environments. Key settings:

- **Headless Mode**: Set to `False` by default for debugging
- **Wait Timeouts**: 10 seconds for element interactions
- **Cycle Delays**: 30 seconds between automation cycles
- **Screenshot Capture**: Enabled for debugging

### Usage

#### Basic Usage

Run the automation script with default settings:

```bash
python faucet-automation.py
```

#### Custom Configuration

Modify the script to customize:

- Number of automation cycles
- Headless mode
- Wait timeouts
- Screenshot capture

#### Manual Metamask Interaction

**Important**: The script requires manual confirmation for Metamask transactions. When prompted:

1. Confirm the transaction in the Metamask popup
2. Wait for the automation to continue
3. Do not close the browser window during execution

## Script Features

### Automation Cycle

Each automation cycle includes:

1. **Navigation**: Navigate to Openfabric testnet
2. **Login**: Attempt Metamask login
3. **Faucet Access**: Navigate to faucet page
4. **Token Request**: Request 100 test OFN tokens
5. **Balance Check**: Verify balance update in dashboard
6. **Transaction Verification**: Check transaction on blockchain explorer

### Error Handling

- Comprehensive exception handling
- Detailed logging for debugging
- Screenshot capture on failures
- Graceful cleanup on errors

### Reporting

The script generates:

- **Console Logs**: Real-time execution feedback
- **Log File**: `faucet_automation.log`
- **JSON Report**: `faucet_automation_report.json`
- **Screenshots**: Debug images for failed operations

## Output Files

### Log Files

- `faucet_automation.log` - Detailed execution logs
- `faucet_automation_report.json` - Structured test results

### Screenshots

- `balance_check_debug.png` - Screenshot when balance check fails
- Additional debug screenshots as needed

## Test Results

The automation generates a comprehensive report including:

- Total cycles executed
- Success/failure rates
- Execution duration
- Detailed step-by-step results
- Error messages and debugging information

## Troubleshooting

### Common Issues

1. **ChromeDriver Issues**
   - Ensure Chrome browser is installed
   - Check Chrome version compatibility
   - Update ChromeDriver if needed

2. **Metamask Connection**
   - Ensure Metamask is installed and configured
   - Check network settings (Openfabric Testnet)
   - Verify wallet connection

3. **Element Not Found**
   - Check if the testnet UI has changed
   - Verify selectors in the script
   - Check network connectivity

4. **Transaction Failures**
   - Ensure sufficient gas fees
   - Check network congestion
   - Verify wallet balance

### Debug Mode

Enable debug mode by modifying the script:

```python
logging.basicConfig(level=logging.DEBUG)
```

### Manual Testing

If automation fails, perform manual testing:

1. Open Chrome with Metamask
2. Navigate to https://openfabric.dev
3. Connect wallet
4. Visit faucet and request tokens
5. Check balance in dashboard

## Security Considerations

- **Test Environment Only**: This script is designed for testnet use only
- **No Private Keys**: Script does not handle private keys
- **Manual Confirmation**: Requires manual Metamask confirmation
- **Safe Testing**: All operations are reversible on testnet

## Contributing

To improve the automation script:

1. Add new test scenarios
2. Improve error handling
3. Add more robust element selectors
4. Enhance reporting capabilities
5. Add support for additional browsers

## License

This automation script is provided for testing purposes only. Use responsibly and in accordance with the Openfabric testnet terms of service.
