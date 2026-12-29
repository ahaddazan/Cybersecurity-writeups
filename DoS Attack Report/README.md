[DoS Attack Report - TCP Port 80 (HTTPS) 40724d6c918b802d880deca24e327184.md](https://github.com/user-attachments/files/36973978/DoS.Attack.Report.-.TCP.Port.80.HTTPS.40724d6c918b802d880deca24e327184.md)
# DoS Attack Report - TCP Port 80 (HTTPS)

## **Objective:**

Assess the availability of the vulnerable machines web service on port 80 during a controlled test.

## Scope:

<u>**Target:**</u>  Metasploit Virtual Machine

<u>**Host:**</u> Kali Linux

<u>**Service:**</u> Webpage on Port 80 

<u>**Environment:**</u> The machine was running a webpage on port 80 (HTTP) which allowed the attacker to create botnets and flood the webpage with numerous SYN flags while not responding to the webpages SYN-ACK flags leaving the webpage on hold affecting the availability causing disruptions to other users sessions.

## Performing the Attack:

### Reconnaissance:

Before attempting to cause disruptions I attempted to scan the Vulnerable Machine with **Nmap** and look for open ports and other vulnerable services running. In other words, I did a reconnaissance on the vulnerable machine.

![stealthscan.png](stealthscan.png)

**Nmap** showed that numerous ports were open including various important ports such as **SSH, HTTP, Telnet and FTP.** However our main aim being **DoS** of the webpage we are going to focus on the HTTP service running on Port 80/TCP. I then went to the **IP Address** associated with the machine on the web browser and got the webpage it was running.

![DosScanrecon.png](DosScanrecon.png)

### Starting the Attack:

To perform the **DoS** attack we are going to use a command found in kali which is:

<aside>
💡

**nping - -tcp-connect -rate=9000000 -c 9000000 -q 10.0.2.10**

</aside>

or we could use another command:

<aside>
💡

**hping3 - -flood 10.0.2.10**

</aside>

Both of these commands will flood the given **IP Address** with TCP packets until the webpage is flooded that it can not operate normally.

After a few seconds it would cause the webpage to timeout and you and any person are failed to gain access.

![ruleappliedDOS.png](ruleappliedDOS.png)

## Mitigating the Attack:

There are a few ways to mitigate the attack one of them being to **Apply firewall rule based on the source IP of these attacks.** However, some adversaries can use **randsource** command to show that the requests are coming from different devices. However, In my case I did not use such command. So, The first step would be to **enable firewall** on the vulnerable machine:

![mitigatingtheattack.png](mitigatingtheattack.png)

Which I did by typing *sudo ufw enable,* this command enables the firewall. The next command or step being checking *netstat | less* command in the vulnerable machine to see the source IP Address of the attacker and blocking it via the following command:

<aside>
💡

sudo ufw deny from 10.0.2.9 

</aside>

Where **10.0.2.9** being my Kali’s NAT Network address:

![denyingfromthesourceip.png](denyingfromthesourceip.png)

After applying the rule, when we try to reach the webpage we are met with a **Connection Timeout Message** which implies that the rule was in affect. Moreover, After applying the rule it is seen that over **TCP SYN** packets are constantly failing:

![commandforDOS.png](commandforDOS.png)

#### DDoS prevention methods

- **Attack surface reduction:** Limiting [attack surface exposure](https://www.cloudflare.com/learning/security/what-is-an-attack-surface/) can help minimize the effect of a DDoS attack. Several methods for reducing this exposure include restricting traffic to specific locations, implementing a [load balancer](https://www.cloudflare.com/learning/performance/what-is-load-balancing/), and blocking communication from outdated or unused ports, protocols, and applications.
- **Anycast network diffusion:** An [Anycast network](https://www.cloudflare.com/learning/cdn/glossary/anycast-network/) helps increase the surface area of an organization’s network, so that it can more easily absorb volumetric traffic spikes (and prevent outages) by dispersing traffic across multiple distributed servers.
- **Real-time, adaptive threat monitoring:** Log monitoring can help pinpoint potential threats by analyzing network traffic patterns, monitoring traffic spikes or other unusual activity, and adapting to defend against anomalous or malicious requests, protocols, and IP blocks.
- **Caching:** A [cache](https://www.cloudflare.com/learning/cdn/what-is-caching/) stores copies of requested content so that fewer requests are serviced by origin servers. Using a [content delivery network (CDN)](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/) to cache resources can reduce the strain on an organization’s servers and make it more difficult for them to become overloaded by both legitimate and malicious requests.
- **Rate limiting:** [Rate limiting](https://www.cloudflare.com/learning/bots/what-is-rate-limiting/) restricts the volume of network traffic over a specific time period, essentially preventing web servers from getting overwhelmed by requests from specific IP addresses. Rate limiting can be used to prevent DDoS attacks that use botnets to spam an endpoint with an abnormal amount of requests at once.

[**Source Cloudflare**](https://www.cloudflare.com/learning/ddos/how-to-prevent-ddos-attacks/#ddos-prevention-methods)

## Key Takeaways:

DoS causes significant disruptions among webpages and its users, it is prevented by rate limiting the amount of requests a specific IP Address can send and also by installing a **WAF (Web Application Firewall).** It is one of the most common type of web application attacks.
