### Current Modules:
- S1: Connectivity
- S2: Reconnaissance
- S3: Smash and Grab
- S4: Ransomware
- S5: Insider Threat Module
- S6: Compromised Host
- S7: Centralized Defense Module
- S8: Web Defense and Resource Sustainability
- S9: CDC Challenge

***
CDC S1 Improvement:
Q: Can we automate or make these tasks any easier? How many things can we do?
   We should start to work in AMP + ThreatGrid + CTR Integration Upfront (enabling API?)

CDC S2 Recon:
Currently: MassScan + Rapid7 InsightVM (Formerly Nexpose)
         : We should add scanning for the new apps on the Web.
         : We need to show that there is much more surface area not just the one website. (VPN, and Exposed Web interface for WSA/ESA. There is also port 25 open, Exchange etc).

CDC S3 "Smash and Grab":
Currently it's a general purpose simple exploit lab. Runs a Web-Based attack against struts and then triggers the IPS. Integrations between R7 and Firepower. 
Suggetions:
          : We have Web Attacks mostly, let's try and change that.
          : We now have SSL Decrypt in the Lab, so we should enable it.

CDC S4 "Ransomware"
Currently the Ransomware lab has some real age. 
1. Py2Exe which is old.
2. Ransomare that is rather generic
3. Need a different C2 console
4. Need to Cryptomining

Suggestion:
          : Add Cryptominig (CryptoJacking somewhere either in Smash and Grab or this module.
          : Modify the ransomware maybe following tactics from Mitre Att&ck. 

CDC S5 "Insider Threat": 
Currently stealthwatch only, 
  - Ping, Pivot, and Exfil
  - Host Lock Alarms
We are missing User Stuff (User activity tracking).
  - Can we add ISE?
  - Can we add OSQuery?
  - Splunk thing?
**- We should add Duo!**
  Duo Automation issue?
  - Trust Endpoint may be the best way for our lab.

CDC S6 "Compromised Endpoint":
  - Contractor Laptop is hacked, vpn in... ISE does quarantine (Fire + ISE)
Suggestions:

CDC S7 "Centralized Defense":
  - S1 - 6 but in Splunk or Q.


