## ⚡ **How the Bot Works**
### **1️⃣ Scheduling Backups**
To schedule a backup, use the following command:  
```/setbck sec:0 min:0 h:3 days:* ip:127.0.0.1 username:root dbname:mydb password:mypassword```

➡️ This command **creates a backup every day at 3:00 AM** for the `mydb` database.  

### **2️⃣ Checking Scheduled Backups**
To view your scheduled backups, use:  
```/listbck```

### **3️⃣ Canceling a Backup**
To cancel a scheduled backup by ID, use:  
```/cancelbck id:1```

To cancel **all scheduled backups**, use:  
```/cancelall```

### **4️⃣ Running an Instant Backup**
To trigger an **immediate** backup, use:  
```/forcebck```

### **5️⃣ Checking Backup History**
To view past backup logs, use:  
```/history```