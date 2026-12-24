# Calculator Web App on AWS EC2

A simple, modern calculator built with HTML, CSS and JavaScript and deployed on an **AWS EC2** instance (Ubuntu) in the **Asia Pacific (Mumbai) – `ap-south-1`** region. The static files are served from `/var/www/html` by a web server running on the instance.

## Screenshots

### 1. Connected to the EC2 instance (EC2 Instance Connect)

The code was deployed by connecting to the server with EC2 Instance Connect and editing `index.html` inside `/var/www/html`.

![EC2 Instance Connect terminal](images/ec2-terminal.png)

### 2. Calculator running in the browser

The app is live and reachable through the instance's public IP.

![Calculator running on EC2](images/calculator-output.png)

## Features

- Basic operations: addition, subtraction, multiplication, division
- Percentage (`%`) and sign toggle (`±`)
- Decimal input
- `AC` (clear all) and backspace (`⌫`)
- Shows the previous expression (e.g. `78 × 9 =`) above the result
- Dark theme with a responsive layout

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | HTML, CSS, JavaScript |
| Web server | Apache  (serving `/var/www/html`) |
| Hosting | AWS EC2 |
| OS | Ubuntu 26.04 LTS |
| Region | Asia Pacific (Mumbai) – `ap-south-1` |

## Project Structure

```
.
├── index.html          # Calculator UI and logic
├── images/
│   ├── ec2-terminal.png
│   └── calculator-output.png
└── README.md
```

## Run Locally

```bash
git clone https://github.com/tallavigneshwar/aws-ec2-calculator.git
cd aws-ec2-calculator
# open index.html in your browser
```

Or serve it with a simple local server:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

## Deploy on AWS EC2

1. **Launch an EC2 instance**
   - AMI: Ubuntu
   - Instance type: `t2.micro` / `t3.micro` (free-tier eligible)
   - Region: `ap-south-1` (Mumbai)

2. **Configure the Security Group** (inbound rules)

   | Type | Port | Source |
   |------|------|--------|
   | SSH | 22 | Your IP (or EC2 Instance Connect range) |
   | HTTP | 80 | 0.0.0.0/0 |

3. **Make sure the subnet is public**
   - Attach an Internet Gateway to the VPC
   - Add a route `0.0.0.0/0 → Internet Gateway` in the route table
   - Enable a public IPv4 address on the instance

4. **Connect to the instance** using *EC2 Instance Connect* (or SSH).

5. **Install a web server**

   ```bash
   sudo apt update
   sudo apt install -y nginx      # or: sudo apt install -y apache2
   sudo systemctl enable --now nginx
   ```

6. **Deploy the code**

   ```bash
   cd /var/www/html
   sudo vim index.html            # paste / edit the calculator code
   # or clone the repo and copy the files:
   # sudo git clone https://github.com/tallavigneshwar/aws-ec2-calculator.git /tmp/app
   # sudo cp -r /tmp/app/* /var/www/html/
   ```

7. **Open in the browser**

   ```
   http://<EC2-PUBLIC-IP>
   ```

   Example: `http://3.7.255.211`

> **Note:** The public IP changes when the instance is stopped and started. Attach an **Elastic IP** if you need a fixed address.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Page doesn't load | Check the Security Group allows inbound HTTP (port 80) |
| Timeout from the internet | Verify the route table has `0.0.0.0/0` → Internet Gateway |
| Default web server page shows | Make sure `index.html` is in `/var/www/html` and restart the server: `sudo systemctl restart nginx` |
| Changes not visible | Hard refresh the browser (`Ctrl + Shift + R`) |

## Future Improvements

- Keyboard input support
- Calculation history
- HTTPS using a domain name and Let's Encrypt
- CI/CD with GitHub Actions to auto-deploy to EC2

## Author

**Vigneshwar Talla** – https://github.com/tallavigneshwar

## License

This project is open source and available under the [MIT License](LICENSE).
