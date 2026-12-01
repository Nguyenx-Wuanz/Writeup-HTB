Sequel is a Tier I box to start for everyone who learn about MySQL.

What we learn from this:
- How to use tool Database MySQL
- How to login with/without passwords
- What is Database

Explain:
What is Database ?
- It's a place to save information for each specific domain of each field you use 
- It's a group of data and must be stored for security or future use

Start the Machine

Task 1: During our scan, which port do we find serving MySQL?

- Port 3306 is a default port for MySQL
```bash
nmap <target_ip>
```

![[Pasted image 20261130144130.png]]


Task 2: What community-developed MySQL version is the target running? 

```Bash
nmap -sV -sC -T4 <ip_target>
```

 *The flags: -sV, -sC and -T4 is a flag use for nmap in order the first one is scan the version. Second is for run default script of nmap. Last one is us for speedup the nmap*
- After using nmap to scan for the full version. We can the that the version of MySQL rightnow is MariaDB 

- MariaDB is a open-source database management systems. It was invent in 2009 as a community-driven fork of MySQL
![[Pasted image 20261130145003.png]]

Task 3: When using the MySQL command line client, what switch do we need to use in order to specify a login username?

- To login to MySQL we have to use the full command:
```bash
mysql -h <ip_target> -P <port> -u <user_name>
```

The answer is: -u

Task 4: Which username allows us to log into this MariaDB instance without providing a password?
- The answer for this is root
- Root is an default username that can grand you access to the database without password
![[Pasted image 20261130150458.png]]

Task 5: In SQL, what symbol can we use to specify within the query that we want to display everything inside a table?

- The symbol for this is * (star / asterisk)

Task 6: In SQL, what symbol do we need to end each query with?

- The symbol for this is ; 

![[Pasted image 20261130150835.png]]

Task 7:  There are three databases in this MySQL instance that are common across all MySQL instances. What is the name of the fourth that's unique to this host?

```bash
show databases;
```

![[Pasted image 20261130151149.png]]

- The answer for this htb

Task 8 -> 10 (Only show use how to get the flag)

- After get into the databases, we can explore the flag
```bash
USE htb;
```

Then 
```bash
SHOW tables;
```

![[Pasted image 20261130151406.png]]

Finally, to get the flag
- We have to go deeper into both tables. To get into it we have to use
```bash
SELECT * from <table_name>
```

![[Pasted image 20261130151613.png]]

Then the last step is sumbit the flag 

![[Pasted image 20261130151743.png]]

That all for box *Sequel* 
			Thanks for reading my Writeup
					Wuanz