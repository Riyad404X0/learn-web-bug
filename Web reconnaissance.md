# Web reconnaissance
Web reconnaissance is the first information-gathering phase of web security testing, bug bounty hunting, or cyberattacks

# tools
ffuf for fuzz subdomin and top level domains

how to use it 

top level domains

ffuf -w /usr/share/wordlists/dirb/common.txt -u http://target.thm/FUZZ

subdomin 

ffuf -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt -u http://target.thm -H "Host: FUZZ.target.thm" 

and add flag -fw for ignoer file has same word 
<img width="1599" height="678" alt="3" src="https://github.com/user-attachments/assets/57837330-ed58-4e76-a04c-5d02550b54b9" />

we need to save our subdomin in etc/hosts in hosts for save DNS record files / type A dns lockup



# reconnaissance on CTF nahamstore
<img width="1599" height="835" alt="2026-12-29_21-03" src="https://github.com/user-attachments/assets/7f3c69ce-fe77-45c8-9fa9-f9e66d76a20d" />
first we need to add machine ip for target in /etc/hosts file for our host-lookup table
<img width="1599" height="779" alt="2" src="https://github.com/user-attachments/assets/37b20a66-5e54-40ed-a0ba-77503b102436" />
secend we need to access something.nahamstore.thm and add to our host file and we get subdomin www. 

# port scan (namp)
<img width="1599" height="836" alt="3" src="https://github.com/user-attachments/assets/e59bacdd-6fc7-4b96-9e0c-c40eacdd699c" />
we get 22 SSH and 80 http and 8000 
and website has admin endpoint 

# fuzz subdomain
<img width="1599" height="832" alt="4" src="https://github.com/user-attachments/assets/35768e83-fede-41f4-ab6c-eb26a230a7ad" />
we get 4 subdomain 

www.nahamstore.thm                    

shop.nahamstore.thm                    

marketing.nahamstore.thm             

stock.nahamstore.thm

# fuzz directory url
<img width="1599" height="834" alt="5" src="https://github.com/user-attachments/assets/f0fa2239-e859-430c-b9c8-dd9738c6b07a" />
we get 9 

let's take look at robots.txt
<img width="1599" height="824" alt="6" src="https://github.com/user-attachments/assets/69e12b98-2ea5-4dc6-9bfc-9078da5c4614" />
we get nathing

let's goes to login /admin 
<img width="1599" height="776" alt="7" src="https://github.com/user-attachments/assets/71883d53-1582-48c2-9e44-a72ddeac12f3" />

go to stock.nahamstore.thm
<img width="1599" height="823" alt="8" src="https://github.com/user-attachments/assets/22515723-ff13-4413-b2d2-5dcc1f69e3ba" />
go to this endpoint in picture
<img width="1599" height="815" alt="9" src="https://github.com/user-attachments/assets/bfb0cb72-734b-4e38-a58c-12536974e88a" />





