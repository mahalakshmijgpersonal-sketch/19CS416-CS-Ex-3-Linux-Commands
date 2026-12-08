## Developed by: MAHALAKSHMI J
## Register number : 212225230162

# 19CS416-CS-Ex-3-Linux-Commands

**Linux** is an open-source operating system, and its kernel is the heart of the OS, facilitating communication between hardware and software. One of the key advantages of Linux is its customizability; developers can modify the Linux kernel to create their own tailored operating systems.

## Linux Commands

Linux commands are executed in the terminal, which is case-sensitive. This guide covers some basic and advanced commands used in Linux.

### 1. `ls` Command

The `ls` command is used to display a list of contents in a directory.

**Syntax:** 
```bash
ls
```

**Output:**
<img width="1042" height="83" alt="image" src="https://github.com/user-attachments/assets/9a09c2e7-41c9-4f93-a877-2ec901c6f9f8" />



### 2. `pwd` Command

The `pwd` command displays the location of the current working directory.

**Syntax:**
```bash
pwd
```

**Output:**
<img width="403" height="244" alt="image" src="https://github.com/user-attachments/assets/6df9604d-a75b-470a-b2cb-ae1e260efaa7" />



### 3. `mkdir` Command

The `mkdir` command is used to create a new directory.

**Syntax:**
```bash
mkdir <directory_name>
```

**Output:**

<img width="1528" height="295" alt="image" src="https://github.com/user-attachments/assets/ba0eb820-bccb-4d5f-aac7-63a037022237" />


### 4. `rmdir` Command

The `rmdir` command is used to delete a directory.

**Syntax:**
```bash
rmdir <directory_name>
```

**Output:**
<img width="831" height="224" alt="image" src="https://github.com/user-attachments/assets/7982f5dc-9613-46a6-8d53-ae4f29d2ab67" />


### 5. `cd` Command

The `cd` command is used to change the current directory.

**Syntax:**
```bash
cd <directory_name>
```

**Output:**
<img width="542" height="184" alt="image" src="https://github.com/user-attachments/assets/3bb714a2-c65d-4070-89b3-1d35a3ac6e03" />


### 6. `cat` Command

The `cat` command is used to create, display, and concatenate files.

**Syntax:**
```bash
cat [OPTION]... [FILE]...
```

**Output:**
<img width="688" height="388" alt="image" src="https://github.com/user-attachments/assets/0f1f2987-91fb-4afb-b0ec-b704c3318e1f" />


### 7. `cp` Command

The `cp` command is used to copy files or directories.

**Syntax:**
```bash
cp <source_file> <destination_file>
```

**Output:**
<img width="598" height="393" alt="image" src="https://github.com/user-attachments/assets/1a6e0c1a-ce15-4c2a-af8c-91db13eba315" />


### 8. `gedit` Command

`gedit` is a general-purpose text editor used to create and edit text files.

**Syntax:**
```bash
gedit <file_name>
```

**Output:**
<img width="457" height="70" alt="image" src="https://github.com/user-attachments/assets/6c858515-3ea2-41f6-847b-a44fcf3c356f" />


### 9. `su` Command

The `su` command provides administrative access to another user.

**Syntax:**
```bash
su <username>
```

**Output:**
<img width="469" height="178" alt="image" src="https://github.com/user-attachments/assets/6fe46d12-777d-4291-a043-ca6c70491b9b" />


### 10. `mv` Command

The `mv` command is used to move a file or directory from one location to another.

**Syntax:**
```bash
mv <file_name> <directory_path>
```

**Output:**
<img width="646" height="568" alt="image" src="https://github.com/user-attachments/assets/e307af59-90ec-4bcf-9320-c82a21db6a51" />


### 11. `rename` Command

The `rename` command is used to rename files.

**Syntax:**
```bash
rename 's/old-name/new-name/' <files>
```

**Output:**
<img width="555" height="79" alt="image" src="https://github.com/user-attachments/assets/abf47035-9197-468d-9116-5798386bd7d7" />


### 12. `head` Command

The `head` command displays the first 10 lines of a file.

**Syntax:**
```bash
head <file_name>
```

**Output:**
<img width="672" height="449" alt="image" src="https://github.com/user-attachments/assets/eae4c287-9e69-4b2e-845b-29f9b15d1782" />


### 13. `tail` Command

The `tail` command displays the last 10 lines of a file.

**Syntax:**
```bash
tail <file_name>
```

**Output:**
<img width="726" height="454" alt="image" src="https://github.com/user-attachments/assets/901c90dc-f09f-441c-a459-5d0287de82a3" />


### 14. `id` Command

The `id` command displays the user ID (UID) and group ID (GID).

**Syntax:**
```bash
id
```

**Output:**
<img width="1912" height="232" alt="image" src="https://github.com/user-attachments/assets/66c12956-f569-4ee6-9194-c26ef8891cf4" />


### 15. `grep` Command

The `grep` command is used to search for a pattern within files.

**Syntax:**
```bash
command | grep <search_word>
```

**Output:**
<img width="969" height="231" alt="image" src="https://github.com/user-attachments/assets/cc19934c-5f09-44b2-b230-9148d46d1f32" />


### 16. `tr` Command

The `tr` command is used to translate or delete characters.

**Syntax:**
```bash
command | tr <old> <new>
```

**Output:**
<img width="793" height="504" alt="image" src="https://github.com/user-attachments/assets/0f728776-1926-4fce-a4d7-053f550fcac6" />


### 17. `chmod` Command

The `chmod` command is used to change the access mode (permissions) of a file.

**Syntax:**
```bash
chmod <options> <permissions> <file_name>
```

**Output:**
<img width="571" height="159" alt="image" src="https://github.com/user-attachments/assets/8bb582ab-85fc-4f18-a8ad-c243dde2c954" />


### 18. `tar` Command

The `tar` command is used to create or extract archive files.

**Syntax:**
```bash
tar [options] [archive-file] [files_to_archive]
```

**Output:**
<img width="736" height="135" alt="image" src="https://github.com/user-attachments/assets/6130a267-a366-4a53-b1f0-97c0f28d5872" />



### 19. `chown` Command

The `chown` command is used to change the ownership of a file.

**Syntax:**
```bash
chown <owner_name> <file_name>
```

**Output:**
<img width="628" height="181" alt="image" src="https://github.com/user-attachments/assets/83d3e8bc-cc72-417a-9bcb-2281aac20838" />



### 20. `make` Command

The `make` command is used to build and maintain groups of programs.

**Syntax:**
```bash
make [-f makefile] [options] [targets]
```

**Output:**
<img width="1101" height="406" alt="image" src="https://github.com/user-attachments/assets/77538465-f798-4b52-9baa-07b2a00a787e" />


### 21. `ifconfig` Command

The `ifconfig` command is used to configure network interfaces.

**Syntax:**
```bash
ifconfig [options] [interface]
```

**Output:**
<img width="1576" height="625" alt="image" src="https://github.com/user-attachments/assets/d4e66daf-979b-4d50-89f6-702e169419bb" />


### 22. `chmod 777` Command

The `chmod 777` command gives read, write, and execute permissions to the owner, group, and others.

**Syntax:**
```bash
chmod 777 <file_name>
chmod -R 777 /path/to/file/or/folder
```

**Output:**
<img width="604" height="169" alt="image" src="https://github.com/user-attachments/assets/43985952-57a3-4c83-b762-01dd79166598" />


### 23. `host` Command

The `host` command is used to display the IP address for a given domain name.

**Syntax:**
```bash
host <domain_name> or <ip_address>
```

**Output:**
<img width="1842" height="232" alt="image" src="https://github.com/user-attachments/assets/98ecdf4a-5b2f-42d8-86f5-5517537cab22" />



### 24. `gzip` Command

The `gzip` command is used to compress files, replacing the original file with a compressed one with a `.gz` extension.

**Syntax:**
```bash
gzip <file1> <file2> <file3>...
```

**Output:**
<img width="1138" height="474" alt="image" src="https://github.com/user-attachments/assets/805dcf7e-ddd8-4c9a-8d47-593c9d555952" />



### 25. `sort` Command

The `sort` command is used to sort the contents of a file alphabetically.

**Syntax:**
```bash
sort <file_name>
```

**Output:**
<img width="610" height="369" alt="image" src="https://github.com/user-attachments/assets/1cada946-d62b-42f3-9dc3-0e594bee45fb" />


### 26. `cal` Command

The `cal` command displays the current month's calendar with the current date highlighted.

**Syntax:**
```bash
cal
```

**Output:**
<img width="605" height="332" alt="image" src="https://github.com/user-attachments/assets/43eb84bc-6276-4083-8769-ed9367cc2b7b" />



### 27. `clear` Command

The `clear` command clears the terminal screen.

**Syntax:**
```bash
clear
```

**Output:**
<img width="1886" height="590" alt="image" src="https://github.com/user-attachments/assets/16226e98-d806-43f4-9d83-df4c5a22c574" />



### 28. `mail` Command

The `mail` command is used to send emails from the command line.

**Syntax:**
```bash
mail
```

**Output:**
<img width="2172" height="724" alt="image" src="https://github.com/user-attachments/assets/b7cccbb8-86fc-4aa2-9369-4fd1547051f0" />



### 29. `df` Command

The `df` command displays the disk space usage of file systems.

**Syntax:**
```bash
df
```

**Output:**
<img width="1561" height="436" alt="image" src="https://github.com/user-attachments/assets/8cf309be-c393-4d4c-b1db-27f9ecf8d0ab" />



### 30. `find` Command

The `find` command is used to search for files in a directory hierarchy.

**Syntax:**
```bash
find <directory> -name <file_name>
```

**Output:**
<img width="898" height="432" alt="image" src="https://github.com/user-attachments/assets/42ee4222-672b-4570-b4a7-984d47786ac2" />


## Result
Linux commands are executed in the linux terminal successfully.
