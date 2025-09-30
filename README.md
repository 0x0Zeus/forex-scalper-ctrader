# Forex Scalper - cTrader Trading Application

A professional Python-based trading application designed specifically for cTrader's Open API, providing advanced forex scalping capabilities with real-time market data integration and automated trading strategies.

## 🚀 Features

### Core Trading Capabilities
- **Real-time Market Data**: Live price feeds and market updates via cTrader's Open API
- **Automated Trading**: Execute scalping strategies with configurable parameters
- **Risk Management**: Built-in stop-loss and take-profit mechanisms
- **Multi-Account Support**: Seamless switching between demo and live trading accounts
- **Order Management**: Market order placement with real-time execution monitoring

### cTrader Integration
- **Open API Connectivity**: Direct integration with cTrader's official Open API protocol
- **Protobuf Communication**: High-performance binary protocol for ultra-low latency
- **Authentication**: Secure OAuth-based authentication with client credentials
- **Live/Demo Support**: Switch between live and demo trading environments
- **Real-time Events**: Comprehensive event handling for trades, executions, and account updates

### User Interface
- **Modern GUI**: Clean, intuitive interface built with Tkinter
- **Real-time Monitoring**: Live account balance, equity, and margin tracking
- **Strategy Configuration**: Easy-to-use strategy parameter adjustment
- **Connection Status**: Visual indicators for API connectivity and authentication status

## 📋 Prerequisites

### System Requirements
- **Python**: 3.7 or higher
- **Operating System**: Windows, macOS, or Linux
- **Memory**: Minimum 4GB RAM recommended
- **Network**: Stable internet connection for real-time data feeds

### cTrader Requirements
- **cTrader Account**: Active demo or live trading account
- **Open API Access**: Application registration with cTrader for API credentials
- **Client Credentials**: Client ID and Client Secret from cTrader's developer portal

## 🛠️ Installation

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/forex-scalper-ctrader.git
cd forex-scalper-ctrader
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure cTrader Credentials

#### Option A: Environment Variables (Recommended)
```bash
# Windows
set CTRADER_CLIENT_ID=your_client_id_here
set CTRADER_CLIENT_SECRET=your_client_secret_here

# Linux/macOS
export CTRADER_CLIENT_ID=your_client_id_here
export CTRADER_CLIENT_SECRET=your_client_secret_here
```

#### Option B: Configuration File
Create or modify `config.json`:
```json
{
  "openapi": {
    "client_id": "your_client_id_here",
    "client_secret": "your_client_secret_here",
    "host_type": "demo",
    "default_ctid_trader_account_id": 12345678
  },
  "general": {
    "default_symbol": "EUR/USD",
    "chart_update_interval_ms": 500
  }
}
```

## 🚀 Quick Start

### 1. Launch the Application
```bash
python main.py
```

### 2. Configure Connection
1. Ensure your cTrader credentials are properly set
2. Select your preferred trading environment (Demo/Live)
3. Click "Connect" to establish API connection

### 3. Start Trading
1. Verify account connection and balance
2. Configure your scalping strategy parameters
3. Enable automated trading when ready

## ⚙️ Configuration

### Trading Parameters
- **Symbol**: Default trading pair (EUR/USD, GBP/USD, etc.)
- **Position Size**: Lot size for trades
- **Stop Loss**: Risk management in pips
- **Take Profit**: Profit target in pips
- **Strategy Settings**: Scalping algorithm parameters

### API Settings
- **Host Type**: Switch between "demo" and "live" environments
- **Account ID**: Specific cTrader trading account identifier
- **Update Interval**: Real-time data refresh rate

## 🔧 Architecture

### Core Components
- **Trader Class**: Main trading engine with cTrader Open API integration
- **GUI Module**: User interface and real-time monitoring
- **Settings Management**: Configuration and credential handling
- **Strategy Engine**: Scalping algorithm implementation

### Technology Stack
- **Python 3.7+**: Core application language
- **ctrader-open-api**: Official cTrader Open API client library
- **Twisted**: Asynchronous networking framework
- **Tkinter**: Native GUI framework
- **Protobuf**: High-performance binary serialization

## 📊 Trading Strategies

### Scalping Algorithms
The application supports various forex scalping strategies:
- **Momentum Scalping**: Quick entries on price momentum
- **Mean Reversion**: Counter-trend scalping opportunities
- **Breakout Trading**: Capitalizing on support/resistance breaks
- **News Scalping**: Rapid execution around high-impact news events

### Risk Management
- **Position Sizing**: Automated lot size calculation
- **Stop Loss**: Mandatory risk protection
- **Take Profit**: Systematic profit taking
- **Maximum Drawdown**: Account protection mechanisms

## 🔒 Security & Compliance

### Data Protection
- **Secure Credentials**: Environment variable support for sensitive data
- **Encrypted Communication**: TLS-protected API connections
- **Local Processing**: All trading logic runs locally on your machine

### Trading Compliance
- **Demo Mode**: Risk-free testing environment
- **Audit Trail**: Comprehensive trade logging
- **Error Handling**: Robust error management and recovery

## 📈 Performance Optimization

### Low Latency Features
- **Direct API Connection**: No intermediate servers
- **Binary Protocol**: Protobuf for minimal overhead
- **Event-Driven Architecture**: Real-time response to market changes
- **Optimized Networking**: Efficient data transmission

### Resource Management
- **Memory Efficient**: Optimized data structures
- **CPU Optimization**: Minimal computational overhead
- **Network Optimization**: Intelligent data caching

## 🐛 Troubleshooting

### Common Issues

#### Connection Problems
- **Invalid Credentials**: Verify your cTrader Client ID and Secret
- **Network Issues**: Check internet connectivity and firewall settings
- **Account Access**: Ensure your trading account is active and accessible

#### Performance Issues
- **High Latency**: Check network connection quality
- **Memory Usage**: Monitor system resources during extended trading
- **API Limits**: Respect cTrader's rate limiting policies

### Debug Mode
Enable verbose logging by modifying the application settings or running with debug flags.

## 📝 API Documentation

### cTrader Open API Integration
This application leverages cTrader's comprehensive Open API, including:
- **Authentication**: OAuth-based security
- **Market Data**: Real-time price feeds and market updates
- **Order Management**: Complete order lifecycle handling
- **Account Information**: Balance, equity, and position tracking

### Supported Operations
- Real-time price subscription
- Market order placement
- Position monitoring
- Account balance tracking
- Trade execution monitoring

## 🤝 Contributing

We welcome contributions to improve this trading application:

1. Fork the repository
2. Create a feature branch
3. Implement your improvements
4. Add comprehensive tests
5. Submit a pull request

### Development Guidelines
- Follow Python PEP 8 style guidelines
- Add type hints for better code clarity
- Include comprehensive error handling
- Document all new features and APIs

## ⚠️ Disclaimer

**Important Trading Notice**: This software is for educational and research purposes. Trading forex involves substantial risk and may not be suitable for all investors. Past performance is not indicative of future results. Always test strategies thoroughly in demo mode before considering live trading.

### Risk Warnings
- **High Risk**: Forex trading carries significant financial risk
- **Demo First**: Always test in demo mode before live trading
- **Professional Advice**: Consider consulting financial professionals
- **Regulatory Compliance**: Ensure compliance with local trading regulations

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For technical support, feature requests, or general inquiries:
- **Issues**: Use GitHub Issues for bug reports and feature requests
- **Documentation**: Check the wiki for detailed guides
- **Community**: Join our trading community discussions

## 🔗 Related Links

- [cTrader Official Website](https://ctrader.com)
- [cTrader Open API Documentation](https://openapi.ctrader.com)
- [Forex Trading Education](https://www.investopedia.com/forex)
- [Risk Management Resources](https://www.babypips.com/learn/forex/risk-management)

---

**Built with ❤️ for the cTrader trading community**
