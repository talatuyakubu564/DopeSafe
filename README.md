# DopeSafe 🗂️ - Blockchain Anti-Doping Registry

## Overview

DopeSafe is a transparent, immutable anti-doping registry built on the Stacks blockchain using Clarity smart contracts. This system provides a decentralized platform for managing athlete profiles and drug test results with complete transparency and tamper-proof records.

## Key Features

### Transparency & Trust
- All test results are permanently recorded on-chain
- Immutable records prevent tampering or deletion
- Public verification of athlete status and testing history
- Zero-knowledge proofs protect sensitive personal data while maintaining transparency

### Athlete Management
- Secure athlete registration and profile management
- Unique athlete identification system
- Status tracking (active, suspended, cleared, etc.)
- Professional and amateur athlete categorization

### Testing Infrastructure
- Comprehensive test result recording
- Multiple test types support (blood, urine, biological passport)
- Authorized testing facility management
- Chain of custody tracking
- Result verification and appeals process

## Smart Contracts

### 1. athlete-registry.clar
Manages athlete profiles, registration, and status tracking:
- **Athlete Registration**: Secure onboarding with unique identifiers
- **Profile Management**: Update athlete information and competitive status
- **Status Control**: Manage suspension, clearance, and activity states
- **Query Functions**: Retrieve athlete data and verify registration status

### 2. doping-tests.clar
Handles all aspects of drug testing and result management:
- **Test Recording**: Log new test results with complete metadata
- **Result Management**: Update and verify test outcomes
- **Facility Authorization**: Manage approved testing laboratories
- **Transparency Features**: Public access to test result summaries
- **Appeal System**: Handle result disputes and investigations

## Technical Architecture

### Data Structures
- **Athletes**: Principal-based identification with comprehensive profiles
- **Test Results**: Immutable records with timestamps and verification status
- **Facilities**: Authorized testing center management
- **Appeals**: Dispute resolution tracking

### Security Features
- **Access Control**: Multi-level permissions for different user types
- **Data Integrity**: Hash-based verification of test results
- **Audit Trail**: Complete history of all system interactions
- **Privacy Protection**: Selective disclosure of sensitive information

## Contract Functions

### Athlete Registry Functions
- `register-athlete`: Add new athlete to the system
- `update-athlete-status`: Modify competitive status
- `get-athlete-info`: Retrieve athlete profile data
- `is-athlete-registered`: Verify registration status
- `suspend-athlete`: Apply disciplinary actions
- `reinstate-athlete`: Remove suspensions after compliance

### Doping Tests Functions
- `record-test-result`: Log new drug test outcomes
- `authorize-facility`: Add approved testing centers
- `verify-test-result`: Confirm result authenticity
- `get-test-history`: Retrieve athlete testing records
- `submit-appeal`: Contest test results
- `resolve-appeal`: Final decision on disputes

## Usage Examples

### Registering an Athlete
```clarity
(register-athlete 
  u1001 
  "John Smith" 
  "Track and Field" 
  "Professional"
)
```

### Recording a Test Result
```clarity
(record-test-result 
  u1001 
  "NEGATIVE" 
  u202301 
  "Blood Sample - EPO Test"
)
```

### Checking Athlete Status
```clarity
(get-athlete-info u1001)
```

## Development Setup

### Prerequisites
- Clarinet CLI installed
- Node.js and npm
- Stacks CLI (optional)

### Installation
```bash
# Clone the project
git clone [repository-url]
cd DopeSafe

# Install dependencies
npm install

# Check contract syntax
clarinet check

# Run tests
clarinet test

# Deploy locally
clarinet integrate
```

### Testing
```bash
# Run all tests
clarinet test

# Check specific contract
clarinet check contracts/athlete-registry.clar
clarinet check contracts/doping-tests.clar
```

## Deployment

### Local Development
```bash
clarinet integrate
```

### Testnet Deployment
```bash
clarinet deploy --testnet
```

### Mainnet Deployment
```bash
clarinet deploy --mainnet
```

## Security Considerations

### Data Privacy
- Athlete personal information is hashed before storage
- Test results include only necessary public information
- Sensitive medical data is stored off-chain with on-chain verification hashes

### Access Control
- Multi-signature requirements for critical operations
- Role-based permissions for different user types
- Time-locked functions for appeal periods

### Audit Trail
- Every action is logged with timestamps
- Immutable history prevents record manipulation
- Public transparency for accountability

## Future Enhancements

1. **Integration APIs**: Connect with existing sports organizations
2. **Mobile Apps**: User-friendly interfaces for athletes and officials
3. **AI Analysis**: Pattern recognition for suspicious testing gaps
4. **Global Standards**: Compliance with WADA and IOC regulations
5. **Real-time Alerts**: Notification system for status changes

## Contributing

1. Fork the repository
2. Create a feature branch
3. Write comprehensive tests
4. Submit pull request with detailed description

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Contact

For questions, suggestions, or partnership opportunities:
- Website: [dopesafe.org](https://dopesafe.org)
- Email: info@dopesafe.org
- GitHub: [DopeSafe Repository](https://github.com/dopesafe/dopesafe)

## Disclaimer

This system is designed to enhance transparency in anti-doping efforts. All users must comply with applicable laws, regulations, and sports governing body requirements. The developers assume no liability for misuse or regulatory non-compliance.

---

**Built with ❤️ for clean sport and athlete integrity**