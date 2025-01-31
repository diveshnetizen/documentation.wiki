# **Setting Up Google Looker Studio with RDS via Bastion Server**  

**Owned by**: Divesh Kumar  
**Last updated**: Dec 25, 2024  
**Reading Time**: 2 min  

---  

## **Step 1: Update RDS Security Group**  
1. **Allow Google Looker Studio IPs**:  
   - Ensure that the RDS **security group** is configured to **allow inbound traffic** from the Google Looker Studio **IPs** for your RDS region.  
   - You can find the **list of IPs** specific to your region in the **Google Looker Documentation**.  

2. **Allow Bastion Server Private IP**:  
   - Add a **rule** to allow inbound traffic from the **private IP** of your **bastion server**.  

---

## **Step 2: Update Bastion Server Security Group**  
1. **Allow Google Looker Studio IPs**:  
   - Configure the **bastion server security group** to **allow inbound traffic** from all Google Looker Studio **IPs**.  

---

## **Step 3: Set Up SSH Tunneling**  
1. **Use SSH tunneling** to connect to the **RDS instance** through the **bastion server**.  
   - This setup exposes **RDS** on your **local machine** at **port 3307**.  

2. **Ensure VPN is Active**:  
   - Make sure your **VPN** is running **before** initiating the SSH tunnel.  

3. **Run SSH Tunnel Command**:  
   ```sh
   ssh -i <path-to-bastion-server-pem-file> -L 3307:<rds-host-endpoint>:3306 ubuntu@<bastion-public-ip> -g
   ```  
   **Example Command**:  
   ```sh
   ssh -i deardoc-tht-prod-key.pem -L 3307:terraform-20210531140957567100000001.cjtztruxn5wp.ap-south-1.rds.amazonaws.com:3306 ubuntu@13.232.193.85 -g
   ```  

---

## **Step 4: Use Ngrok to Forward Port 3307**  
1. **Set up Ngrok on your local machine**:  
   - Visit the **Ngrok dashboard** to find setup steps for **all OS platforms**.  

2. **Add a Credit/Debit Card** (for verification, no charge).  

3. **Forward Local Port 3307** using Ngrok:  
   ```sh
   ngrok tcp 3307
   ```  

4. **Retrieve Host and Port**:  
   - After running the command, Ngrok will provide a **host and port**.  
   - Use these credentials **along with your database name, username, and password** in **Google Looker Studio**.  

---

## **Final Step: Configure Google Looker Studio**  
- In **Google Looker Studio**, use the **host and port** provided by **Ngrok**, along with your **database credentials**, to connect to the **RDS instance**.  

---

## **Notes**  
✅ Ensure all **security group** configurations are **saved and applied**.  
✅ **Verify VPN connectivity** before starting the **SSH tunneling process**.  
✅ **Ngrok credentials will change** each time you restart Ngrok unless you use a **reserved TCP address**.  

---
