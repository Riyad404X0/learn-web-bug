# Web reconnaissance
Web reconnaissance is the first information-gathering phase of web security testing, bug bounty hunting, or cyberattacks

# tools
ffuf for fuzz subdomin and top level domains

how to use it 

top level domains
ffuf -w /usr/share/wordlists/dirb/common.txt -u http://target.thm/FUZZ

subdomin 
ffuf -w /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt -u http://target.thm -H "Host: FUZZ.target.thm"
