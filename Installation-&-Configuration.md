## ⚙ **Installation & Configuration**
### **1️⃣ Requirements**
- **Discord Server** (with administrator permissions)  
- **Node.js** (min. **16.6.0**)  
- **NPM or Yarn**  
- **MySQL Database**  

### **2️⃣ Installation**
1. **Clone the repository**:
   ```bash
   git clone https://github.com/YourRepo/BackupBot.git
   cd BackupBot
   ```
2. **Install dependencies**:
   ```bash
   npm install
   ```
3. **Create a configuration file**:
   - Copy `config.example.json` to `config.json`:
   ```bash
   cp config.example.json config.json
   ```
   - Fill in the `config.json` file with your details:
     ```json
     {
       "TOKEN": "YOUR_DISCORD_BOT_TOKEN",
       "CLIENT_ID": "YOUR_CLIENT_ID",
       "GUILD_ID": "YOUR_GUILD_ID",
       "BCK_CHANNEL_ID": "BACKUP_NOTIFICATION_CHANNEL_ID",
       "DM_USER_ID": "USER_ID_FOR_DM_ALERTS"
     }
     ```
4. **Run the bot**:
   ```bash
   node bot.js
   ```