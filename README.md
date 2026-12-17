<h1>System Programming</h1>
<h3>Useful Links: </h3>
<ul>
  <li>https://medium.com/@boutnaru/the-linux-concept-journey-syscalls-system-calls-efcd7703e072</li>
  <li>https://education.github.com/git-cheat-sheet-education.pdf</li>
  <li>https://linux.die.net/man/2/</li>
  <li>https://linux.die.net/man/5/core</li>
  <li>https://thelearningjourneyebooks.com/ebooks/TheLinuxConceptJourney_v5_April2025.pdf</li>
  <li>https://medium.com/write-a-catalyst/the-complete-linux-commands-cheat-sheet-for-devops-engineers-part-1-abcd6e3b33b6</li>
</ul>

<h3>Command: </h3>
<table>
  <tr>
    <th>Command</th>
    <th>Description</th>
  </tr>

  <tr>
    <td>
      <pre><code>Objdump --source binary_name
    OR
    objdump -S binary_name</code></pre>
    </td>
    <td>Display source code mixed with assembly output.</td>
  </tr>

  <tr>
    <td><code>objdump -f binary_name</code></td>
    <td>Display file header.</td>
  </tr>

  <tr>
    <td><code>objdump -x binary_name</code></td>
    <td> Show all headers.</td>
  </tr>

  <tr>
    <td><code>objdump -d binary_name</code></td>
    <td> Shows assembly code of the executable.</td>
  </tr>

   <tr>
    <td><code>objdump -h binary_name</code></td>
    <td> Displays sections like .text, .data, .bss.</td>
  </tr>

   <tr>
    <td><code>objdump -t binary_name</code></td>
    <td> Shows functions, variables, symbols.</td>
  </tr>

  <tr>
    <td><code>objdump -s binary_name</code></td>
    <td> Displays raw contents (hex + ASCII).</td>
  </tr>
  
  <tr>
    <td><code>ulimit -f</code></td>
    <td>To query the maximum possible size of files written to by the shell process.</td>
  </tr>

  <tr>
    <td><code>ulimit -a</code></td>
    <td>All resource limit. (It's per process not system-wide).</td>
  </tr>

  <tr>
    <td><code>ulimit -aS</code></td>
    <td>Display all Soft resource limit values.</td>
  </tr>

  <tr>
    <td><code>ulimit-aH</code></td>
    <td>Display all hard resource limit values.</td>
  </tr>

  <tr>
    <td><code>meld</code></td>
    <td>The meld command is used to compare and merge files or directories visually. It’s extremely handy for system programming, code reviews, config diffs, and resolving conflicts.</td>
  </tr>

  <tr>
    <td><code>grep -irl</code></td>
    <td><b>i : </b>case insensitive<br><b>r :</b>recursive<br><b>l :</b>list of file (instead of  matching line) <br><b>e.g:</b>grep -irl sys_read include  ---> search sys_read in include dir (recursive, case insensitive, list of files).</td>
  </tr>

  <tr>
    <td><code>strace ./binary_name</code></td>
    <td>Provide details what all system calls a user space program is calling
        e.g strace ./a.out.</td>
  </tr>

  <tr>
    <td><code>strace -c ./binary_name</code></td>
    <td>Count  time,  calls, and errors for each system call and report a summary on program exit.</td>
  </tr>

  <tr>
    <td><code>strace -f -o strace.out bash silence_date.sh</code></td>
    <td>
      <ul>
        <li><b>-f(follow):</b>Track child processes. Since bash will fork a new process to run the date command, this is essential to see what date is doing.
        </li>
        <li><b>-o strace.out: </b>Save the massive amount of technical data to a file instead of flooding your terminal.
        </li>
      </ul>
    </td>
  </tr>

   <tr>
    <td><code>readelf -d binary_name</code></td>
    <td>Display list of all .so files on which the given binary is dependent.</td>
  </tr>

  <tr>
    <td><code>grep ^b</code></td>
    <td>^b is a regular expression meaning:<br>
    <ul>
      <li> ^ → start of the lineg. </li>
      <li> b → the line must begin with the letter b.</li>
    </ul>
    </td>
  </tr>
  
   <tr>
    <td><code>echo $$</code></td>
    <td>prints the Process ID (PID) of the current shell.<br>
    <ul>
      <li> $ is a special shell variable that always contains the PID of the shell instance you're running. </li>
      <li> echo $ simply outputs that number.</li>
    </ul>
    </td>
  </tr>
  
  <tr>
    <td><code>!!</code></td>
    <td>Repeat last executed cmd.</td>
  </tr>

  <tr>
    <td><code>!$</code></td>
    <td>Take argument of the last cmd.</td>
  </tr>

  <tr>
    <td><code>!sudo</code></td>
    <td>Prepends sudo to your last command (e.g., sudo !!)</td>
  </tr>

  <tr>
    <td><code>!abc</code></td>
    <td>Re-runs the most recent command that started with "abc".</td>
  </tr>

  <tr>
    <td><code>!?abc?</code></td>
    <td>Re-runs the most recent command containing "abc" anywhere in the line.</td>
  </tr>

  <tr>
    <td><code>!n</code></td>
    <td>Re-runs a specific command line number n from your history list.</td>
  </tr>
  
  <tr>
    <td><code>!-n</code></td>
    <td>Last back nth executed cmd.</td>
  </tr>

  <tr>
    <td><code>$?</code></td>
    <td>Termination status of the last executed program!</td>
  </tr>
  
  <tr>
    <td><code>dd</code></td>
    <td>The dd command in Linux is used for low-level copying and conversion of data. It is powerful and often used for disk operations.<br>
      <mark>dd is dangerous if used incorrectly:</mark>
      <ul>
        <li>It can overwrite disks and delete data permanently.</li>
        <li>Double-check if= and of= before running. </li>
      </ul>
      <b>e.g: </b>dd if=/dev/zero of=file.bin bs=1M count=10
      <b>It creates a file filled with zeros.</b>
      <ul>
        <li><b>if=/dev/zero: </b>Input source = infinite stream of zero bytes</li>
        <li><b>of=file.bin: </b>Output file = file.bin (will be created)</li>
        <li><b>bs=1M</b>Block size = 1 MB</li>
        <li><b>count=10 </b>Number of blocks = 10</li>
      </ul>
      <b>Result: </b>Creates a file named file.bin of size 10 MB
    </td>
  </tr>

  <tr>
    <td><code>date -d @timestamp </code></td>
    <td>It would convert the time stamp in human readable format. e.g if from log file timastap you want to convert.</td>
  </tr>

  <tr>
    <td>
      <pre><code>/lib/aarch64-linux-gnu/libc.so.6
      OR
      /lib/x86_64-linux-gnu/libc.so.6</code></pre>
    </td>
    <td>When we run the library as an executable, it displays various text, including its version number.</td>
  </tr>

  <tr>
    <td><code>pstree </code></td>
    <td>Display all running processes in a <b>hierarchical tree format.</b><br>
      This cmd reveals:
      <ul>
        <li>Parent-child process relationships</li>
        <li>Service hierarchies</li>
        <li>Background processes</li>
        <li>Running applications</li>
      </ul>
    </td>
  </tr>

  <tr>
    <td><code>size binary_name</code></td>
    <td>Displays the size of the text, initialized data, and uninitialized data(bss) segments of a binary executable.</td>
  </tr>

  <tr>
    <td><code>printenv</code></td>
    <td>Displays the current environment variable list.</td>
  </tr>

  <tr>
    <td><code>mtrace</code></td>
    <td>mtrace is a GNU C Library (glibc) tool used to detect memory leaks in C programs. It tracks every malloc and free call to ensure they match up.
      <ol>
        <li><b>Modify your C code:</b><br>Include <mcheck.h> and call mtrace() at the start of main().</li>
        <li><b>	Set the envrinment variable:</b><br>
          <mark><b>LD_PRELOAD=/lib/aarch64-linux-gnu/libc_malloc_debug.so.0 MALLOC_TRACE=./mtrace.log ./mtrace_test</b></mark>
        </li>
        <li><b>Run the program with mtrace tool and log file.</b><br>
          <mark><b>mtrace ./mtrace_test ./mtrace.log(show the memleak in the process <mtrace_test here>)</b></mark>
        </li>
      </ol>
    </td>
  </tr>

  <tr>
    <td><code>ls /proc/PID/task | wc -l</code></td>
    <td>Count the threads in your process.</td>
  </tr>

  <tr>
    <td><code>top -H -p [PID]</td>
    <td>Find which thread is consuming the most CPU. (The -H flag instructs top to show individual threads).</td>
  </tr>

  <tr>
    <td><code>cat /proc/[PID]/task/[TID]/status</td>
    <td>Check the status of a specific thread.</td>
  </tr>

  <tr>
    <td><code>lsblk</td>
    <td>see all available block devices and identify your drive. This command provides a clean overview of:
      <ul>
        <li>Disks</li>
        <li>Partitions</li>
        <li>Mount points</li>
        <li>Storage hierarchy</li>
      </ul>
    </td>
  </tr>

  <tr>
    <td><code>head /proc/meminfo</code></td>
    <td>Running head /proc/meminfo gives you a raw, real-time snapshot of how your system is juggling memory.
      <br>Unlike the free command, which simplifies things, this file pulls data directly from the kernel's data structures.
      <b><mark>Breaking Down the Top 5 Lines:</mark></b>
      <ol>
        <li><b>MemTotal: </b>The total usable RAM (physical RAM minus a few reserved bits for the kernel).</li>
        <li><b>MemFree: </b>RAM that is completely untouched. Note: In Linux, a low number here is usually fine!</li>
        <li><b>MemAvailable: </b>This is the most important number.
          <br>It estimates how much memory is actually available for starting new applications without swapping.
          <br>It includes MemFree plus reclaimable caches.
        </li>
        <li><b>Buffers: </b>Temporary storage for raw disk blocks (waiting to be written to the drive).</li>
        <li><b>Cached: </b>The "Page Cache." Linux uses "empty" RAM to store files you've recently read, making the system feel much faster.</li>
      </ol>
    </td>
  </tr>

  <tr>
    <td><code>systemctl enable --now process_name</td>
    <td>It will start the process immediately.</td>
  </tr>

  <tr>
    <td><code>systemctl restart process_name</td>
    <td>Restart the process.</td>
  </tr>

  <tr>
    <td><code>curl [option] URL</td>
    <td>curl (short for "Client URL") is a powerful command-line tool used to transfer data to or from a server using various network protocols,
      <br>such as HTTP, HTTPS, FTP, and more. It is widely used by developers for testing APIs, downloading files, and automating web tasks
      <br>directly from the terminal.</td>
  </tr>

  <tr>
    <td><code>id</td>
    <td>Gives user details. If you see uid=0(root), you are logged in with root.</td>
  </tr>

  <tr>
    <td><code>ls -d</td>
    <td>list directories themselves, rather than listing the files inside those directories.</td>
  </tr>

  <tr>
    <td><code>ctrl+A, press Esc</td>
    <td>Copy Mode. you can use arrow to move up/down  then press Esc again to exit.</td>
  </tr>

  <tr>
    <td><code>ps</td>
    <td>Displays information about active processes.
      <ul>
        <li><b>-L: </b>Displays information about active processes.</li>
        <li><b>-A: </b> Displays all processes.</li>
        <li><b>a: </b>Shows processes for all users (not just the current user).</li>
        <li><b>u: </b>Displays the process's user/owner and additional details in a user-oriented format.</li>
        <li><b>x: </b>Includes processes that are not attached to a terminal (like daemons).</li>
        <li><b>Z: </b>display SELinux security context</li>
      </ul>
    </td>
  </tr>

  <tr>
    <td><code>hostnamectl</td>
    <td>This provides: 
      <ul>
        <li>Hostname</li>
        <li>Operating system version</li>
        <li>Kernel information</li>
        <li>Architecture</li>
        <li>Virtualization details</li>
      </ul>
    </td>
  </tr>

  <tr>
    <td><code>ip addr</td>
    <td>This shows: 
      <ul>
        <li>Network interfaces</li>
        <li>Assigned IP addresses</li>
        <li>Interface states</li>
        <li>Virtual interfaces</li>
      </ul>
    </td>
  </tr>

  <tr>
    <td><code>ip route</td>
    <td>This reveals: 
      <ul>
        <li>Default gateways</li>
        <li>Static routes</li>
        <li>Routing priorities</li>
        <li>Network paths</li>
      </ul>
    </td>
  </tr>

   <tr>
    <td><code>systemctl list-units --type=service --state=running</td>
    <td>This shows: 
      <ul>
        <li>Web servers</li>
        <li>Databases</li>
        <li>Monitoring agents</li>
        <li>Security tools</li>
        <li>Scheduled services</li>
      </ul>
    </td>
  </tr>

  <tr>
    <td><code>df -h</td>
    <td>This highlights: 
      <ul>
        <li>Available capacity</li>
        <li>Mounted filesystems</li>
        <li>Partition utilization</li>
      </ul>
    </td>
  </tr>

  <tr>
    <td><code>free -h</td>
    <td>This provides: 
      <ul>
        <li>Total memory</li>
        <li>Used memory</li>
        <li>Available memory</li>
        <li>Swap allocation</li>
      </ul>
    </td>
  </tr>

  <tr>
    <td>
      <ol>
        <li><code>crontab -</code></li>
        <li><code>ls /etc/cron*</code></li>
      </ol>
    </td>
    <td>Automated jobs frequently explain: 
      <ul>
        <li>Unexpected file changes</li>
        <li>Generated reports</li>
        <li>Cleanup operations</li>
        <li>Backups</li>
        <li>Log rotations</li>
      </ul>
    </td>
  </tr>

  <tr>
    <td><code>whoami</code></td>
    <td>The <b>whoami</b> command displays the currently logged-in username.</td> 
  </tr>

  <tr>
    <td><code>id</code></td>
    <td>The <b>id</b> command displays the user ID and group information.
      <ul>
        <li><b>id -un :</b> The -un flag is used to print the username.</li>
      </ul>
    </td> 
  </tr>

  <tr>
    <td><code>cat</code></td>
    <td>cat means concatenate.
      <ol>
        <li><b>cat > file.txt :</b> --> Create a File Using cat.<br>
          <b>Now type:</b><br>Hello Linux<br>Learning commands<br><b>Press:</b><br>
          CTRL + D<br>This saves the file.
        </li>
        <li><mark>cat -n file.txt</mark>--> View Line Numbers</li>
        <li><mark>cat -s file.txt</mark>--> Remove Empty Lines While Viewing</li>
        <li><mark>cat -E file.txt</mark>--> Show End of Each Line</li>
        <li><mark>cat file1.txt file2.txt</mark>--> Combine Multiple Files</li>
        <li><mark>cat file1.txt file2.txt  > combined.txt</mark>-->  save combined output</li>
      </ol>
    </td> 
  </tr>

  <tr>
    <td><code>ss -tulpn</code></td>
    <td>A quick overview of listening services.<br>
      <b>ss: Inspect the Network Stack, Not Just Open Ports</b>
    </td>
  </tr>

  <tr>
    <td><code>ss -ant</code></td>
    <td>Investigate established TCP sessions.<br>
      <b>Useful during:</b><br>
      <ul>
        <li>Unexpected outbound connections</li>
        <li>Service verification</li>
        <li>Connection leak investigations</li>
        <li>Incident response</li>
        <li>Network troubleshooting</li>
      </ul>
    </td>
  </tr>

  <tr>
    <td><code>lsof -p &lt;PID&gt;</code></td>
    <td>List of files opened by a process.</td>
  </tr>

  <tr>
    <td><code>lsof -i</code></td>
    <td>Show all network connections.<br>
      <b>lsof -i :8080 --></b>Show processes listening on the port 8080<br>
      <b>lsof -iTCP -sTCP:LISTEN --></b>Show listening TCP ports only.
    </td>
  </tr>

  <tr>
    <td><code>lsof +D /path/to/directory</code></td>
    <td>Find which process is using a directory.</td>
 </tr>

 <tr>
   <td><code>lsof -t -i :8080</code><br>
   <code>kill -9 $(lsof -t -i :8080)</code>
   </td>
   <td>To find the process using port 8080 and kill it.</td>
 </tr>

 <tr>
   <td><code>lsof | grep deleted</code></td>
   <td>Deleted log files may continue consuming disk space while a running process still holds an open file descriptor.</td>
 </tr>

 <tr>
   <td><code>journalctl -u nginx</code></td>
   <td>Systems using systemd centralize logs through the system journal.<br>
     Instead of searching individual files, query by service.<br>
	 <mark>journalctl -u nginx --since "2026-07-10 13:30"  --></mark> Instead of opening individual log files, reconstruct the timeline surrounding the incident.
   </td>
 </tr>

 <tr>
   <td><code>journalctl --since "30 minutes ago"</code></td>
   <td>Recent activity</td>
 </tr>

 <tr>
   <td><code>journalctl -b</code></td>
   <td>Current boot</td>
 </tr>

 <tr>
   <td><code>journalctl -b -1</code></td>
   <td>Your computer crashed. Maybe it froze and you held the power button. Maybe the screen went black. Maybe it rebooted by itself with no warning.<br>
     <b>The -b flag filters by boot. -1 means the previous boot, the one that ended in the crash.</b>This shows everything the system logged during that session,<br> from startup to the last entry before it went down.
   </td>
 </tr>

 <tr>
   <td><code>journalctl -b -1 -e </code></td>
   <td>The output is long. Start at the end, which is where the crash happened.</td>
 </tr>

 <tr>
   <td><code>journalctl -xe</code></td>
   <td>View the system journal.</td>
 </tr>

 <tr>
   <td><code>journalctl -f</code></td>
   <td>Follow logs live.</td>
 </tr>

 <tr>
   <td><code>journalctl -k</code><br>
	   OR<br>
	<code>dmesg -T</code></td>
   <td>Inspect kernel activity.</td>
 </tr>

 <tr>
   <td><code>vmstat</code></td>
   <td>Shows average system statistics since the last boot<br>
     <ul>
       <li>	vmstat -s      # Memory and event statistics</li>
       <li>vmstat -d       # Disk statistics</li>
       <li>vmstat -a       # Active/inactive memory</li>
       <li>vmstat -t 1 5   # Add timestamp</li>
       <li>vmstat -w       # Wide output</li>
     </ul>
   </td>
 </tr>

 <tr>
   <td><code>vmstat 1</code></td>
   <td>Refreshes statistics every 1 second.</td>
 </tr>

 <tr>
   <td><code>vmstat 1 5</code></td>
   <td>Displays 5 samples at 1-second intervals.</td>
 </tr>

 <tr>
   <td><code>find /var/log -mtime -1</code></td>
   <td>Locate recently modified files.</td>
 </tr>

 <tr>
   <td><code>find / -type f -size +500M</code></td>
   <td>Search for files exceeding a specific size.</td>
 </tr>

 <tr>
   <td><code>find /home -user alice</code></td>
   <td>Identify files owned by a specific user.</td>
 </tr>

 <tr>
   <td><code>xargs</code></td>
   <td>xargs transforms that output into input for another command.<br>
     <b>e.g<br>
       <mark>find . -name "*.log" | xargs grep "ERROR"</mark>
     </b>
   </td>
 </tr>

 <tr>
   <td><code>find . -type d -empty | xargs rmdir</code></td>
   <td>remove empty directories.</td>
 </tr>

 <tr>
   <td><code>tee</code></td>
   <td>tee duplicates data streams.<br>
   <b>e.g.<br>
     <mark>journalctl -u nginx | tee errors.log</mark><br></b>
     The log appears on the terminal while simultaneously being written to a file.
   </td>
 </tr>

 <tr>
   <td><code>watch</code></td>
   <td>Continuous Observation.<br>
     <b>e.g.</b><br>
     watch -n 2 "ss -ant" <br>
     OR<br>watch -n 1 "free -h"<br>
     The command executes automatically at fixed intervals.
   </td>
 </tr>

 <tr>
   <td><code>diff</code></td>
   <td>Compare two files.<br><b>e.g.</b><br>
     <mark><b>diff nginx.conf nginx.conf.backup</b></mark>
   </td>
 </tr>

 <tr>
   <td><code>env</code></td>
   <td>Display the current execution environment.</td>
 </tr>

 <tr>
   <td><code>ps -eo pid,user,%cpu,%mem,cmd --sort=-%cpu | head</code></td>
   <td>Details to identifies which process is consuming CPU.</td>
 </tr>

 <tr>
   <td><code>ps -eo pid,state,cmd</code></td>
   <td>Process state
     <ul>
       <li>	R Running</li>
       <li>S Sleeping </li>
	     <li>D Uninterruptible sleep</li>
	     <li>Z Zombie</li>
     </ul>
   </td>
 </tr>

 <tr>
   <td><code>iptables -L <br>OR<br>nft list ruleset</code></td>
   <td>Confirm firewall rules.</td>
 </tr>

 <tr>
   <td><code>uptime</code></td>
   <td>uptime is a Linux command that shows how long the system has been running, along with load averages.</td>
 </tr>

 <tr>
   <td><code>swapon --show</code></td>
   <td>
     <b><mark>swapon --show</mark></b> displays the system's active swap devices/files and their usage.<br>
     <ul>
       <li><b>NAME: </b>Swap file or partition</li>
       <li><b>TYPE: </b>file or partition</li>
       <li><b>SIZE: </b>Total swap size</li>
       <li><b>USED: </b>Currently used swap</li>
       <li><b>PRIO: </b>Swap priority</li>
     </ul>
   </td>
 </tr>

 <tr>
   <td><code>du -sh *</code></td>
   <td>Disk usage inside directories.</td>
 </tr>

 <tr>
   <td><code>dig google.com</code></td>
   <td>DNS detail</td>
 </tr>

 <tr>
   <td><code>sudo apt autoremove</code></td>
   <td>Remove unused packages.</td>
 </tr>

 <tr>
   <td><code>sudo apt clean</code></td>
   <td>Clear package cache.</td>
 <tr>

 <tr>
   <td><code>cat /proc/sys/fs/file-nr</code></td>
   <td>reveals system-wide file descriptor usage.</td>
 </tr>

 <tr>
   <td><code>iostat -xz 1</code></td>
   <td>shows storage saturation.<br><mark><b>%util 99.8</b></mark></td>
 </tr>

 <tr>
   <td><code>ausearch -ts recent</code></td>
   <td>Search recent activity.</td>
 </tr>

 <tr>
   <td><code>ausearch -f /etc/nginx/nginx.conf</code></td>
   <td>Investigate modifications to critical files.</td>
 </tr>

 <tr>
	 <td><code>nohup</code></td>
	 <td>Keeps the process running after logout.<br>
	 	<b>Without nohup:</b><br>
		 <mark><b>python app.py</b></mark><br>Logout, process stops.<br>
		<b>With nohup: </b><br>
		 <mark><b>nohup python app.py &</b></mark><br><b>Output:</b><br>
		 appending output to nohup.out. Meaning Output saved in  nohup.out file.<br>
		 <b>Redirect output:</b><br>
		 <mark><b>nohup python app.py > app.log 2>&1 &</b></mark><br><b>Meaning:</b><br>
		 stdout → app.log<br>stderr → app.log<br><br><b>Real Time Example<br>Run deployment:<br>
		 <mark>nohup ./deploy.sh > deploy.log 2>&1 &</mark></b><br>Close the terminal. Deployment continues.
	 </td>
 </tr>

 <tr>
	 <td><code>curl</code></td>
	 <td>curl (short for "Client URL") .<br><b>options:</b>
		 <ol>
			 <li><b>-I:</b>Show Response Headers.<br>
			 	<ul>
			 		<li><mark><b>curl -I https://example.com</mark>  --></b> Useful for checking status code, server info, redirects.</li>
				</ul>
			 </li>
			 <li><b>-O:</b> Download a File.<br>
				<ul>
					<li><mark><b>curl -O https://example.com/file.zip</mark> --></b> Saves with original filename.</li>
					<li><mark><b>curl -o backup.zip https://example.com/file.zip</mark>  --></b> Save with Custom Name.</li>
				</ul>
			 </li>
			 <li><b>-L:</b> Follow Redirects.
			 	<ul>
					<li><mark><b>curl -L https://example.com</mark>   --></b>  Useful when URL redirects.</li>
				</ul>
			 </li>
			 <li><b>-X:</b> Send POST Request<br>
				 <ul>
					 <li><mark>curl -X POST https://api.example.com/login  </mark></li>
					 <li><b>Send JSON Data:</b><br>
						 <mark>curl -X POST https://api.example.com/users \<br>
						 -H "Content-Type: application/json" \<br>
						 -d '{"name":"john"}'</mark>
					 </li>
				 </ul>
			 </li>
			 <li><b>-u:</b> Basic Authentication<br>
				 <ul>
					 <li><mark>curl -u admin:password https://example.com</mark></li>
				 </ul>
			 </li>
			 <li><b>Test API Response Code Only:</b><br>
				 <ul>
					 <li><mark>curl -o /dev/null -s -w "%{http_code}\n" https://example.com</mark></li>
				 </ul>
			 </li>
		 </ol>
	 </td>
 </tr>

 <tr>
	 <td><code>wget</code></td>
	 <td>
		 wget downloads files from the internet. It is simple and script-friendly.<br><b>Options:</b><br>
		 <ol>
			 <li><b>Basic download:</b><br>
				 <mark>wget https://example.com/file.zip</mark>
			 </li>
			 <li><b>-O : Save with Custom Name</b><br>
			 	<mark>wget -O backup.zip https://example.com/file.zip</mark>
			 </li>
			 <li><b>-c: Resume Interrupted Download. Very useful for large files.</b><br>
			 	<mark>wget -c https://example.com/file.zip</mark>
			 </li>
			 <li><b>-b: Download in Background</b><br>
				 <mark>wget -b https://example.com/file.zip</mark>
			 </li>
			 <li><b>--limit-rate: Limit Download Speed</b><br>
			 	<mark>wget --limit-rate=500k https://example.com/file.zip</mark>
			 </li>
			 <li><b>--mirror: Download Entire Website</b><br>
				 <mark>wget --mirror https://example.com</mark>
			 </li>
			 <li><b>--user=username --password=password: Download with Authentication</b><br>
			 	<mark>wget --user=username --password=password https://example.com/file.zip</mark>
			 </li>
		 </ol>
	 </td>
 </tr>

 <tr>
	 <td><code>nslookup</code></td>
	 <td>nslookup checks DNS resolution. If a domain is not opening, this command helps you check whether DNS is working. <br>
	 	<b>Options:</b><br>
		 <ol>
			 <li><b>Basic Lookup:</b><br><mark>nslookup google.com</mark></li>
			 <li><b>Query Specific DNS Server:</b><br><mark>nslookup google.com 8.8.8.8</mark></li>
			 <li><b>Find Mail server(mx) records:</b><br><mark>nslookup -query=mx gmail.com</mark></li>
			 <li><b>Find Name server(ns) records:</b><br><mark>nslookup -query=ns google.com</mark></li>
			 <li><b>Reverse DNS Lookup (Find hostname from IP).</b><br><mark>nslookup 8.8.8.8</mark></li>
			 <li><b>Interactive Mode<br>Start:</b><br><mark>nslookup</mark></li>
			 <li><b>Then:</b><br><mark>set type=mx<br>google.com</mark></li>
		 </ol>
	 </td>
 </tr>

 <tr>
	 <td><code>traceroute google.com<br>OR<br>tracepath google.com</code></td>
	 <td>Where exactly is the packet dying?<br>What it shows:<br>
		 <ul>
			 <li>All hops between server and destination</li>
			 <li>Where packet stops</li>
			 <li>RTT per hop (delay)</li>
		 </ul>
	 </td>
 </tr>

 <tr>
	 <td><code>^old^new</code></td>
	 <td>Fix Typos Instantly. Instead of pressing up and manually editing it, use the ^old^new substitution trick:<br>
	 <b>e.g:</b><br>
		 git chekcout main<br>^chekcout^checkout<br>This replaces chekcout with checkout in the last command and runs it immediately.
	 </td>
 </tr>

 <tr>
 	<td><code>last</code></td>
	<td>This shows a list of every user who has logged in, when they logged in, where they logged in from, and how long the session lasted. The most recent entries appear at the top.
	</td>
 </tr>

 <tr>
	 <td><code>chmod u-w &lt;folder/filename&gt;</code></td>
	 <td>Remove owner write permission.</td>
 </tr>
 
 <tr>
	 <td><code>chmod g+w &lt;folder/filename&gt;</code></td>
	 <td>Add group write permission.</td>
 </tr>
 <tr>
	 <td><code>chmod o+w,o-rx &lt;folder/filename&gt;</code></td>
	 <td>Modify others.</td>
 </tr>

 <tr>
	 <td><code>chown -Rv sachin.market data2<br>chmod -Rv o+w,o-r data2</code></td>
	 <td>Recursive Changes.<br><mark>-R =</mark>recursive<br>
	 	<mark>-v = </mark>verbose
	 </td>
 </tr>

 <tr>
	 <td><code>timedatectl</code></td>
	 <td>Check the current time zone</td>
 </tr>

 <tr>
 	<td><code>rsync</code></td>
	<td>rsync is a powerful file synchronization and copy tool commonly used on Linux/macOS. It transfers only the differences between source and destination, making it much faster<br> than repeated cp or scp operations.<br>
		<mark><b>rsync [options] source destination</b></mark><br>
		<mark><b>-a               :</b></mark> Archive mode (preserve permissions, timestamps, symlinks<br>
		<mark><b>-v               :</b></mark> Verbose output
		<mark><b>-z               :</b></mark> Compress data during transfer
		<mark><b>                 :</b></mark> Human-readable sizes
		<mark><b>-P               :</b></mark> Show progress and allow resume
		<mark><b>--delete  	      :</b></mark> Remove files not present in source
		<mark><b>--dry-run        :</b></mark> Preview changes only
		<mark><b>--include='*/'   :</b></mark> It is an rsync filter rule that includes all directories in the file selection process. It's commonly used together with --exclude='*' <br>
			when you want to copy only certain files but still allow rsync to traverse the directory tree.<br>
		<b>Example:</b><br>
		<mark>rsync -av \<br>
			--include='*/' \<br>
			--include='*.txt' \<br>
			--exclude='*' \<br>
			src/ dest/
		</mark><br><b>Meaning:</b><br>
		<ol>
			<li><b>--include='*/' →</b>include all directories.</li>
			<li><b>--include='*.txt' →</b> include .txt files</li>
			<li><b>--exclude='*' →</b>exclude everything else.</li><br>
		</ol>
		<b>Another common pattern:</b><br>
			<mark>rsync -av \<br>
           --include='*/' \<br>
           --include='*.c' \<br>
           --include='*.h' \<br>
           --exclude='*' \<br>
           project/ backup/</mark><br>
		<b>This copies only C source and header files while preserving the directory structure.</b><br>
		<b>Common examples:</b><br>
		<ol>
			<li><b>Copy a directory locally</b><br>
				<mark>rsync -av ~/src/ ~/backup/src/</mark>
			</li>
			<li><b>Copy to a remote server</b><br>
				<mark>rsync -avz ~/project/ user@server:/home/user/project/</mark>
			</li>
			<li><b>Copy from a remote server</b><br>
				<mark>rsync -avz user@server:/var/logs/ ./logs/</mark>
			</li>
			<li><b>Preview changes without copying</b><br>
				<mark>rsync -av --dry-run ~/src/ ~/backup/src/</mark>
			</li>
			<li><b>Mirror source to destination (delete extra files)</b><br>
				<mark>rsync -av --delete ~/src/ ~/backup/src/</mark>
			</li>
			<li><b>Creates dir2/dir1/</b><br>
				<mark>rsync -av dir1 dir2</mark>
			</li>
			<li><b> Copies the contents of dir1 into dir2.</b><br>
				<mark>rsync -av dir1/ dir2</mark>
			</li>
		</ol>
	</td>
 </tr>

<tr>
	<td><code>mpstat</code></td>
	<td><b>CPU statistics since boot.<br>
		Example:</b><br>
		<ol>
			<li><b>mpstat 2           --></b> Sample every 2 seconds</li>
			<li><b>mpstat 2 5         --></b> Sample every 2 seconds, 5 times</li>
			<li><b>mpstat -P ALL  1   --></b>Displays utilization for each CPU core every second. It immediately shows whether one specific core is overloaded while others are idle.</li>
			<li><b>mpstat -I ALL      --></b> Interrupt statistics</li>
			<li><b>mpstat -A          --></b>Everything (CPU + interrupts + NUMA)</li><br>
		</ol>
		<table>
			<tr>
				<td>%usr</td>
				<td>Time spent running user processes</td>
			</tr>
			<tr>
				<td>%sys</td>
				<td>Time spent in kernel/system code</td>
			</tr>
			<tr>
				<td>%iowait</td>
				<td>CPU waiting for disk/network I/O</td>
			</tr>
			<tr>
				<td>%idle</td>
				<td>CPU idle time</td>
			</tr>
			<tr>
				<td>%irq</td>
				<td>Hardware interrupt handling</td>
			</tr>
			<tr>
				<td>%soft</td>
				<td>Software interrupt handling</td>
			</tr>
		</table>
	</td>
</tr>

<tr>
	<td><code>sar -u 1 5</code></td>
	<td>
		<ul>
			<li><b>sar →</b>System Activity Reporter (part of the sysstat package).</li>
			<li><b>-u  →</b>Report CPU utilization.</li>
			<li><b>1   →</b>Sample every <b>1 second.</b></li>
			<li><b>5   →</b>Collect <b>5 samples.</b></li><br>
		</ul>
		<b>So you'll get CPU statistics every second for 5 seconds.<br>Key columns:</b><br>
		<ul>
			<li><b>%user        →</b>CPU time spent running user applications.</li>
			<li><b>%system      →</b>CPU time spent in the kernel.</li>
			<li><b>%iowait      →</b>CPU waiting for disk/network I/O.</li>
			<li><b>%idle        →</b>Idle CPU time.</li><br>
		</ul>
		<b>Useful variants:</b><br>
		<b>sar -u ALL 1 5</b>             # per-CPU statistics
		<b>sar -q 1 5</b>                 # run queue/load averages
		<b>sar -r 1 5</b>                 # memory statistics
		<b>sar -n DEV 1 5</b>             # network interface statistics<br>
		<b>A common quick check on a server is:</b><br>
		<mark>sar -u 1 5</mark><br>
		If <b>%idle</b> is very low and <b>%user</b> or <b>%system</b> is high, the CPU is busy. If <b>%iowait</b> is high, the bottleneck is often storage rather than CPU.
	</td>
</tr>

<tr>
	<td><code>smem</code></td>
	<td><b>smem</b> is a Linux memory reporting tool that provides a more accurate view of memory usage than tools like ps, top, or free because it accounts for <b>shared memory</b> between processes.<br>
		It reports memory using three important metrics: <b>RSS, USS,</b> and <b>PSS</b>.<br>
		<b>Useful Commands:</b><br>
		<ol>
			<li><b>smem -r           --></b> Short by Largest memory consumers first.</li>
			<li><b>smem -k           --></b> Human-readable units</li>
			<li><b>smem -s rss -r    --></b> Sort by RSS</li>
			<li><b>smem -s uss -r    --></b> Sort by USS</li>
			<li><b>smem -u           --></b> Show memory usage by user</li>
			<li><b>smem -w           --></b> System-wide summary</li>
			<li><b>sudo smem -tk     --></b> This shows total memory usage with human-readable units and is useful when investigating memory pressure or identifying the biggest memory consumers on a Linux system.</li>
		</ol>
	</td>
</tr>

<tr>
	<td><code>sync && echo 3 | sudo tee /proc/sys/vm/drop_caches</code></td>
	<td>Clear the page cache (rarely needed, but useful as an emergency valve). Treat this as temporary relief, not a fix — the cache refills quickly,<br>
		and clearing it can briefly make things slower rather than faster.
	</td>
</tr>

<tr>
	<td><code>rg (ripgrep)</code>
		<ol>
			<li>rg &lt;word_to_search&gt;<br>OR<br></li>
			<li>rg "&lt;phrase to search&gt;"</li>
		</ol>
	</td>
	<td>To search for the given word in the current directory.<br>
		<ul>
			<li>faster than "grep -r"</li>
			<li>Colored output</li>
			<li>Recursive by default</li>
			<li>Skips binary files automatically</li>
		</ul>
	</td>
</tr>

<tr>
	<td><code>xdg-open &lt;file-or-url&gt;</code></td>
	<td>xdg-open is a Linux command that opens a file or URL using the system's default application. e.g pdf in adobe pdf reader etc.</td>
</tr>

<tr>
	<td><code>echo "your-command-here" | at 15:30</code></td>
	<td>This schedules your-command-here to run once, at 3:30pm today. No file to edit. No recurring entry to remember to delete afterward. It runs once, then it’s gone.</td>
</tr>

<tr>
	<td><code>echo "notify-send 'Reminder' 'Time to leave for your meeting'" | at 14:00</code></td>
	<td>This sends a desktop notification, but only once, at exactly 2pm. Nothing repeats tomorrow. Nothing lingers in a schedule file waiting to be cleaned up later.</td>
</tr>

<tr>
	<td><code>comm -12 file1.txt file2.txt</code></td>
	<td>Finds Every Line Two Files Have in Common.<br>
		<b>comm</b> compares two files, line by line, and organizes the results into three possible categories. Lines only in the first file. Lines only in the second file. Lines found in both.<br>
		The <b>-12</b> part tells comm to hide the first two categories, showing you only the third, the lines both files actually share.
	</td>
</tr>

<tr>
	<td><code>stat &lt;file_name&gt;</code></td>
	<td>To check the metadata of a file, use the stat command. It displays all core filesystem metadata, including file size, permissions, inode number, and timestamps.</td>
</tr>

<tr>
	<td><code>wc</code></td>
	<td>The wc (word count) command in Linux is used to count lines, words, characters, and bytes in a file.<br>
	<ul>
		<li><b>-l, --lines: </b>Counts the number of newlines (lines).</li>
		<li><b>-w, --word: </b>Counts the number of words (delimited by spaces).</li>
		<li><b>-c, --bytes: </b>Counts the number of bytes.</li>
		<li><b>-m, --chars: </b>Counts the number of characters (different from bytes for multi-byte characters like emojis).</li>
		<li><b>-L, --max-line-length: </b>Prints the length of the longest line in bytes.</li>
		<li><b>--files0-from=F: </b>Reads input from the files specified by NUL-terminated names in file F.</li>
	</ul>
	</td>
</tr>

<tr>
	<td><code>sort -k4nr</code></td>
	<td>The command sort -k4nr sorts data based on the 4th column, treating it as a number, in reverse (descending) order.
		<ul>
			<li><b>-k4: </b>Specifies the key (column) to sort by. In this case, it targets the 4th column.</li>
			<li><b>n: </b>Enables numerical sorting. Without this, 10 would mistakenly sort before 2 because alphabetical sorting only evaluates the first digit.</li>
			<li><b>r: </b>Triggers reverse sorting, organizing the data from highest to lowest instead of the default lowest to highest.</li>
		</ul>
	</td>
</tr>

<tr>
	<td><code>ltrace &lt;binary_name&gt;</code></td>
	<td>ltrace is used to display all library APIs in the process-execution path. (Similary as strace is used to trace all system calls).</td>
</tr>

<tr>
	<td><code>lsb_release</code></td>
	<td>The lsb_release (Linux Standard Base Release) command is a built-in utility used to print distribution-specific information about your Linux operating system.<br>
		It provides an efficient way to find out your exact Linux distribution name, version number, and code name, which is incredibly useful for writing cross-platform shell 		scripts.<br>
		<b>Options: <br>------------<br></b>
		<ul>
			<li><b>-a, --all: </b>Displays all available system information in a structured list.</li>
			<li><b>-i, --id: </b>Prints the Distributor ID string (e.g., Ubuntu, Debian, CentOS).</li>
			<li><b>-r, --release: </b>Prints the specific release version number of the OS (e.g., 24.04).</li>
			<li><b>-c, --codename: </b>Prints the distribution release codename (e.g., noble, jammy, bookworm).</li>
			<li><b>-d, --description: </b>Prints a single-line descriptive summary of the operating system.</li>
			<li><b>-s, --short: </b>Strips out header labels to print only the raw value (crucial for assigning shell variables).</li>
		</ul>
	</td>
</tr>

<tr>
	<td><code>df</code></td>
	<td><b><mark>Disk Free</mark></b><br>
		The df (disk free) command in Linux and Unix-like operating systems displays the amount of available and used storage space on mounted filesystems.<br>
		<b>Options: <br>------------</b><br>
		<ul>
			<li><b>-h: </b>Show in Human-Readable Format. Converts block numbers into easily digestible sizes like Megabytes (M) or Gigabytes (G) based on powers of 1024.</li>
			<li><b>-T: </b>Include Filesystem Types.</li>
			<li><b>-i: </b>Check Inode Utilization.</li>
			<li><b>-t: </b>Filter pecific Formats.</li>
			<li><b>-x: </b>Exclude Specific Formats.<br>
				<b>e.g: <br>------</b><br>
				<mark><b>df -t ext4</b></mark> # Show only ext4 filesystems. <br>
				<mark><b>df -x tmpfs</b></mark> # Exclude temporary tmpfs layers. <br>
			</li>
			<li><b>--total: </b>Display a Grand Total. Appends a summary line at the bottom calculating the net totals across all listed items.<br>
				<mark><b>df -h --total</b></mark>
			</li>
		</ul>		
	</td>
</tr>

<tr>
	<td><code>nl</code></td>
	<td><b>number line.</b><br>
		<b><mark>nl &lt;Option&gt; &lt;Parameter&gt;</mark></b><br>
		The <b><mark>nl (number lines)</mark></b> command in Linux and Unix-like operating systems reads lines from a file or standard input and writes them to standard output 		with line numbers added.<br>
		<b><mark>Option: <br>--------</mark></b><br>
		<ul>
			<li><b>-b or --body-numbering= : </b>Number All Body Lines (Including Blanks).</li>
			<li><b>-i: </b>Change the Numbering Increment</li>
			<li><b>-v: </b>Change the Starting Number. Starts the count from a number other than 1.</li>
			<li><b>rn: </b>Right-justified, no leading zeros (Default).</li>
			<li><b>rz: </b>Right-justified, padded with leading zeros.</li>
			<li><b>ln: </b>Left-justified, no leading zeros.<br>
				<b>e.g:<br>
				<mark>nl -n rz filename.txt</mark></b> # -n rz: Sets the number format to Right-justified with leading Zeros (rz).
			</li>
			<li><b>-w: </b>Modify Number Width. <br>
				<b>e.g: </b>nl -w 3 filename.txt
			</li>
			<li><b>-s: </b>Use a Custom Separator String.</li>
		</ul>
		<b><mark>Parameter: <br>----------</mark></b>
		<ul>
			<li><b>a (Number all lines): </b>Numbers every single line, including blank lines.</li>
			<li><b>t (Number non-empty lines): </b>Default behavior for the body section. It skips blank lines.</li>
			<li><b>n (No line numbers): </b>Default behavior for headers and footers. No numbers are printed.</li>
			<li><b>pREGEXP (Number matching regex): </b>Only numbers lines containing a match for the specified basic regular expression.</li>
		</ul>
	</td>
</tr>

<tr>
	<td><code>dmsetup info</code></td>
	<td>Running sudo dmsetup info without any arguments will output detailed status and technical metadata for all active Device Mapper devices on your system.
</td>
</tr>

<tr>
	<td><code>blkid</code></td>
	<td>Running blkid (Block Device Attributes) without any arguments will locate and print the attributes—such as the <b>UUID (Universally Unique Identifier), File System Type 		(TYPE),</b> and <b>Volume Label (LABEL)</b>—for all active block devices on your system.
	</td>
</tr>

<tr>
	<td><code>dd if=/dev/zero of=disk.img bs=1M count=1024</code></td>
	<td>This command will create a blank, 1 Gigabyte virtual disk image named disk.img in your current working directory.<br>
		<ul>
			<li><b>if=/dev/zero: </b>The <b>Input File.</b> This tells the command to read character data from /dev/zero, a special Linux subsystem device that generates a 					continuous stream of null bytes (zeros).
			</li>
			<li><b>of=disk.img: </b>The <b>Output File.</b> This is the destination file that will store your raw disk image.</li>
			<li><b>bs=1M: </b>The <b>Block Size.</b> It tells dd to read and write data in chunks of 1 Megabyte at a time.</li>
			<li><b>count=1024: </b>The <b>Total Blocks.</b> It instructs the command to write exactly 1,024 blocks. (1,024 blocks × 1 Megabyte = 1,024 MB or exactly
				<b>1 GB</b>).
			</li>
		</ul>
	</td>
</tr>

<tr>
	<td><code>sudo losetup -f ./disk.img</code></td>
	<td>That command will successfully bind your 1 GB virtual disk image to the next available loop device on your system!<br>
		<ul>
			<li><b>-f flag : </b>the Linux kernel automatically selected an unused slot to prevent overwriting an existing mount.</li>
		</ul>
	</td>
</tr>

<tr>
	<td><code>losetup -a</code></td>
	<td>Display which loop device was assigned.</td>
</tr>

<tr>
	<td><code>sudo mkfs.ext4 /dev/loop8</code></td>
	<td>Format the newly created loop device with the ext4 filesystem. Here loop8 is the output of losetup -a cmd.<br>
		<b>Next, Mount it to read and write files: </b>
		<ul>
			<li>Create a target folder (mount point): <br>
				<mark><b>sudo mkdir -p /mnt/myvirtualdisk</b></mark>
			</li>
			<li>Mount the loop device to that folder: <br>
				<mark><b>sudo mount /dev/loop8 /mnt/myvirtualdisk</b></mark>
			</li>
			<li>Verify it is mounted and check the space: <br>
				<mark><b>df -h /mnt/myvirtualdisk </b></mark> <br>
			</li>
		</ul>
		To make it persistent, pls update the disk.img file entry in /etc/fstab file.
	</td>
</tr>

<tr>
	<td><code>vgcreate</code></td>
	<td>The <b>vgcreate</b> command is used in Linux to create a Volume Group (VG) within the Logical Volume Manager (LVM) architecture. It pools together one or more physical<br> storage devices (Physical Volumes, or PVs) into a single, cohesive unit of storage space.
	</td>
</tr>

<tr>
	<td><code>pvs</code></td>
	<td>The <b>pvs</b> command is used in Linux <b>LVM (Logical Volume Manager)</b> to display a quick, clean summary of your Physical Volumes (PVs). It gives you an immediate <br>look at which physical drives or partitions are hooked into LVM, how much space they have, and which Volume Groups (VGs) they belong to.<br><b>Output: <br>--------</b><br>
		<table>
			<tr>
				<th>PV</th>
				<th>VG</th>
				<th>Fmt</th>
				<th>Attr</th>
				<th>PSize</th>
				<th>PFree</th>
			</tr>
			<tr>
				<td>/dev/nvme0n1p3</td>
				<td>ubuntu-vg </td>
				<td>lvm2</td>
				<td>a--</td>
				<td>&lt;196.95g </td>
				<td>0</td>
			</tr>
		</table>
	<ul>
		<li><b>PV: </b>The physical disk or partition name (e.g., /dev/nvme0n1p3).</li>
		<li><b>VG: </b>The <b>Volume Group</b> that this disk is currently assigned to. If it's blank, the disk is initialized for LVM but hasn't been added to a group yet.</li>
		<li><b>Fmt: </b>The LVM format version (usually lvm2).</li>
		<li><b>Attr: </b>Status attributes. The most common is a--, which means <b>active.</b></li>
		<li><b>PSize: </b>The total physical size of the disk allocated to LVM.</li>
		<li><b>PFree: </b>The unallocated, <b>free space</b> remaining on that disk that has not yet been assigned to a Logical Volume (LV).</li>
	</ul>
</td>
</tr>

<tr>
	<td><code>vgs</code></td>
	<td>The vgs command is used in Linux LVM (Logical Volume Manager) to display a clean, high-level summary of your Volume Groups (VGs). It allows you to quickly see how many 		disks are pooled together, how many virtual partitions (Logical Volumes) have been carved out, and how much total free space is left in the pool.<br>
		<b>Output: <br>-----------</b><br>
		<table>
			<tr>
				<th>VG</th>
				<th>#PV</th>
				<th>#LV</th>
				<th>#SN</th>
				<th>Attr</th>
				<th>VSize</th>
				<th>VFree</th>
			</tr>
			<tr>
				<td>ubuntu-vg</td>
				<td>1</td>
				<td>1</td>
				<td>0</td>
				<td>wz--n-</td>
				<td>&lt;196.95g</td>
				<td>0</td>
			</tr>
		</table>
		<ul>
			<li><b>VG: </b>The name of the <b>Volume Group.</b></li>
			<li><b>#PV: </b>The number of <b>Physical Volumes</b> (physical disks or partitions) assigned to this group.</li>
			<li><b>#LV: </b>The number of <b>Logical Volumes</b> (virtual partitions) created inside this group.</li>
			<li><b>#SN: </b>The number of LVM <b>Snapshots</b> currently active.</li>
			<li><b>Attr: </b>Status attributes. The most common is wz--n-, which breaks down to:</li><br>
				<ul>
					<li><b>w: </b>Writeable</li>
					<li><b>z: </b>Resizable</li>
					<li><b>n: </b>Normal allocation policy</li>
				</ul>
			<li><b>VSize: </b>The total aggregated storage capacity of the entire Volume Group.</li>
			<li><b>VFree: </b>The remaining free space available in the pool to either create new Logical Volumes or expand existing ones.</li>
		</ul>
	</td>
</tr>

<tr>
	<td><code>vgcfgbackup</code></td>
	<td>The <b>vgcfgbackup</b> command is used in Linux to manually back up the layout and metadata of your Volume Groups (VG). It saves a text-based blueprint of how your LVM 		setup is structured—including all Physical Volumes (PVs), Volume Groups (VGs), and Logical Volumes (LVs).<br>
		<b><mark>sudo vgcfgbackup</mark></b><br>
		By default, LVM automatically saves these backup configuration files into the <b>/etc/lvm/backup/ </b>directory, named exactly after the Volume Group itself. We can 			change it using below cmd:<br>
		<b><mark>sudo vgcfgbackup -f /tmp/vgbackup-$(date+%d-%m-%y)</mark></b>
	</td>
</tr>

<tr>
	<td><code>vgcfgrestore</code></td> 
	<td>The <b>vgcfgrestore</b> command is used in Linux to restore the metadata layout and structural blueprint of a Volume Group (VG) from a text-based backup file.<br>
		<b><mark>sudo vgcfgrestore [options] VolumeGroupName</mark></b>
	</td>
</tr>

<tr>
	<td><code>Kill -s SIGCHLD &lt;ppid&gt;</code></td>
	<td>Send the SIGCHLD signal</td>
</tr>

<tr>
	<td><code>ip -s link<br>OR<br>ip -stats link</code></td>
	<td>Displays detailed performance statistics for all network interfaces on a system.</td>
</tr>

<tr>
	<td><code>chroot</code></td>
	<td><b><mark>change root</mark><br>
		It is an operation that changes the apparent root directory (/) for the current running process and its children. A program run inside this modified environment cannot 		see or access files outside the designated directory tree. This isolated environment is commonly referred to as a <b>"chroot jail".</b><br>
		<ul>
			<li><b>System Recovery: </b>Fixing a broken system from a Live USB (e.g., reinstalling the GRUB bootloader, rebuilding initramfs, or resetting a forgotten root 					password).</li>
			<li><b>Package Building: </b>Compiling software inside a clean, isolated environment to ensure host packages do not interfere.</li>
			<li><b>Software Portability & Compatibility: </b>Running an entirely separate Linux distribution (or a 32-bit environment on a 64-bit host).</li>
		</ul>
	</td>
</tr>

<tr>
	<td><code>lsns</code></td>
	<td>See namespaces currently in use.</td>
</tr>

<tr>
	<td><code>/proc/&lt;pid&gt;/ns</code></td>
	<td>Show namespaces in use by the process.</td>
</tr>

<tr>
	<td><code>unshare --fork --mount-proc -p -U zsh</code></td>
	<td>unshare command can be used to run processes in new namespaces. unshare command will isolate(unshare) the new environment from the current namespace.<br>
		<b><mark>unshare --fork --mount-proc -p -U zsh</mark></b>to run zsh in its own user and process namespace.
	</td>
</tr>

<tr>
	<td><code>nsenter</code></td>
	<td>The Linux command <b>nsenter</b> (short for <b>namespace</b> enter) is a powerful administration utility that allows you to execute programs within the namespaces of 			other existing processes. While chroot limits a process to a specific directory tree, nsenter takes isolation context much further.<br>
		<ul>
			<li><b>chroot: </b> Only isolates the filesystem (/).</li>
			<li><b>nsenter: </b>Can isolate everything. It allows you to enter specific kernel-partitioned namespaces, including:
				<ul>
					<li><b>-net (Network): </b>Access the target's unique IP addresses, routing tables, and firewall rules.</li>
					<li><b>--pid (Process ID): </b>View the process tree exactly as the target container sees it.</li>
					<li><b>--mount (Mount): </b>See the specific filesystem layout and mount points of the target.</li>
					<li><b>--ipc / --uts / --user / --cgroup / --time: </b>Inter-process communication, hostname, user mappings, control groups, and independent
						system clocks. </li>
				</ul>
			</li><br>
			<mark><b>nscenter -a -t 3974 ps aux</b></mark>
			<li><b>-t: </b>identifies the process ID of the namespace process.</li>
			<li><b>-a: </b>just a reference to all the namespaces that this process might be running.</li>
		</ul>
	</td>
</tr>

<tr>
	<td><code>systemd-nspawn</code></td>
	<td>The Linux command <b>systemd-nspawn</b> is a built-in utility that <b>spawns a command or an entire Linux operating system inside a lightweight namespace
		container.</b>
	</td>
</tr>

<tr>
	<td><code>whois &lt;domain_name&gt;</code></td>
	<td>Owner of the domain.<br><b>e.g</b><br>
		<mark>whois google.com   --> </mark> you get a full block of information back, pulled directly from the domain’s official registration record.
	</td>
</tr>

<tr>
	<td><code>systemd-analyze blame</code></td>
	<td>You get a full list back, every service that ran during your last boot, sorted from slowest to fastest. Each line names a specific service, <br>
		followed by exactly how long it took to finish loading during startup.
	</td>
</tr>

<tr>
	<td><code>fzf</code></td>
	<td>zf is a popular command-line fuzzy finder that lets you quickly search and select items such as files, directories, command history, Git branches,<br>
		processes, and more from your terminal. It uses fuzzy matching, so you can type only parts of a name and still find what you're looking for.<br>
		<b>Example:</b><br>
		<ol>
			<li><b>Search files:</b><br>
				<mark>find . -type f | fzf </mark>
			</li>
			<li><b>Open selected file in Vim:</b><br>
				<mark>vim $(find . -type f | fzf)</mark>
			</li>
			<li><b>Search command history: </b><br>
				<mark>history | fzf</mark>
			</li>
			<li><b>Select a Git branch: </b><br>
				<mark>git branch | fzf</mark>
			</li>
		</ol>
	</td>
</tr>

<tr>
	<td><code>su -c</code></td>
	<td>su -c is used in Linux/Unix to run a command as another user (typically root) without starting an interactive shell.<br>
		<b>Syntax:</b><br>
		<mark>su -c "command"</mark><br>
		<b>Example: </b><br>
		<ol>
			<li><b>Run a command as root: </b><br>
				<mark>su -c "systemctl restart nginx"</mark>
			</li>
			<li>Run multiple commands</li>
		</ol>
	</td>
</tr>

<tr>
	<td><code>tree</code></td>
	<td>Instead of clicking through folders one by one, you immediately see the entire hierarchy.</td>
</tr>

<tr>
	<td><code>ncdu /</code></td>
	<td>You’ll get an interactive view showing: <br>
		<ol>
			<li> Largest directories </li>
			<li> Largest files </li>
			<li> Space consumption breakdown </li>
		</ol>
	</td>
</tr>

<tr>
	<td><code>timeout</code></td>
	<td>Instead of trusting a command to finish on its own, you can set an expiration date.<br>
		<ul>
			<li><mark>timeout 30 ping google.com   --> </mark>The command automatically stops after thirty seconds.</li>
			<li><mark>timeout 5m python script.py </mark><li>
		</ul>
	</td>
</tr>

<tr>
	<td><code>column</code></td>
	<td>Organize the output.<br>
		<mark>cat users.txt | column -t -s ","</mark>
	</td>
</tr>

<tr>
	<td><code>pv</code></td>
	<td>Pipe viewer.  For large operation, you can see the process.<br>
		<b>e.g:</b><br>
		<mark>cat huge_backup.tar | pv | gzip > backup.tar.gz</mark><br>
		You get:<br>
		<ul>
			<li> Throughput </li>
			<li> Completion percentage </li>
			<li> Estimated time remaining </li>
			<li> Data processed </li>
		</ul>
	</td>
</tr>

<tr>
	<td>systemd-analyze plot</td>
	<td>systemd-analyze plot generates a graphical timeline of the boot process showing when each systemd service started and how long it took to initialize.<br>
		It outputs an SVG graphic that visualizes service startup timing and boot dependencies.
	</td>
</tr>

<tr>
	<td><code>systemd-cgls</code></td>
	<td>Display cgroup list.</td>
</tr>

<tr>
	<td>systemd-cgtop</td>
	<td>Display cgroup information like top command interface.</td>
</tr>

<tr>
	<td>systemctl --user show-environment</td>
	<td>Display systemd user environment. Set in: <br>
		<mark>~/.config/environment.d</mark>
	</td>
</tr>

<tr>
	<td><code>systemd --user</code></td>
	<td>start a new user systemd manager manually. We can't do it because a user manager must be started within a proper login session and cgroup hierarchy.</td>
</tr>

<tr>
	<td><code>systemctl --user import-environment</code></td>
	<td>Import .bashrc and .bash_profile.</td>
</tr>

<tr>
	<td><code>loginctl show-user kumarip</code></td>
	<td>loginctl is the correct tool to investigate whether you have a systemd user session.<br>
		<mark>loginctl show-user kumarip   --> </mark>displays systemd-logind's view of the user account kumarip.<br>
		<ul>
			<li><mark>loginctl → </mark>utility to query and manage logins, sessions, seats, and users handled by systemd-logind.</li>
			<li><mark>show-user → </mark>display detailed properties of a user.</li>
			<li><mark>kumarip → </mark>the username whose information you want to inspect.</li>
		</ul>
	</td>
</tr>

<tr>
	<td><code>date -d "+90 days"</code></td>
	<td>What the Date Will Be in Exactly 90 Days.</td>
</tr>

<tr>
	<td><code>bknod &lt;device_name&gt; &ltb/c&gt; major/minor_number</code><br>
		<code><mark> b --> </mark>block device</code><br>
		<code><mark>C --> </mark>char device</code>
	</td>
	<td>Create node.</td>
</tr>

<tr>
	<td><code>udevadm monitor</code></td>
	<td>udevadm monitor is used to <b>watch device events </b>in real time. It displays events generated by the Linux kernel and processed by udev whenever devices are added, removed, or changed.</td>
</tr>
</table>

<h3>Gdb commands: </h3>
<table>
  <tr>
    <th>Command</th>
    <th>Use</th>
  </tr>

  <tr>
    <td><code>info registers lr</code></td>
    <td>
      Return Address isn't always on the stack immediately;
      it's often stored in the <b>Link Register (lr or x30)</b>.
    </td>
  </tr>

  <tr>
    <td><code>x/3i $pc</code></td>
    <td>
      Show the next 3 instructions.
    </td>
  </tr>

  <tr>
    <td><code>x/i $pc</code></td>
    <td>
      You can see the exact assembly instruction at that spot by running this command.
    </td>
  </tr>

  <tr>
    <td><code>info registers pc</code></td>
    <td>
      Program Counter (PC) register info.
    </td>
  </tr>
</table>

<h3>Files:</h3>
<table>
  <tr>
    <th>File</th>
    <th>Use/Description</th>
  </tr>

  <tr>
    <td><code>/etc/security/limits.conf</code></td>
    <td>Config file for resource limit. Set limits on system resources for users or groups.</td>
  </tr>

  <tr>
    <td><code>/dev/zero</code></td>
    <td>
      <ul>
        <li>/dev/zero is a pseudo‑device that produces an infinite stream of null bytes (\0) when read.</li>
        <li>Reading from /dev/zero returns:<br>00000000 00000000 00000000 00000000 ...</li>
      </ul>
    </td>
  </tr>

  <tr>
    <td><code>/proc/sys/kernel/pid_max</code></td>
    <td>Process id max limit.</td>
  </tr>

  <tr>
    <td><code>/proc/[PID]/status</code></td>
    <td>It is a virtual file that provides a human-readable summary of the current status for the process with PID.</td>
  </tr>

  <tr>
  <td><code>/proc/&lt;PID&gt;/maps</code></td>
  <td>
    The Linux kernel generates a text-based representation of the
    <b>Virtual Memory Areas (VMAs)</b>.
  </td>
</tr>

<tr>
  <td><code>/proc/&lt;PID&gt;/cmdline</code></td>
  <td>
    The command-line arguments of any process can be read via this file.
  </td>
</tr>

<tr>
  <td><code>/proc/&lt;PID&gt;/environ</code></td>
  <td>
    Environment list of the process.
  </td>
</tr>

<tr>
  <td><code>/etc/fstab</code></td>
  <td>
    The <code>/etc/fstab</code> (file systems table) file is a system
    configuration file that contains information about all available disks
    and partitions and indicates how they should be automatically initialized
    or mounted into the system.
  </td>
</tr>

<tr>
  <td><code>/proc/&lt;PID&gt;/mounts</code></td>
  <td>
    Mount points for this process.
  </td>
</tr>

<tr>
  <td><code>/proc/PID/fd/</code></td>
  <td>
    The directory <code>/proc/[PID]/fd/</code> contains symbolic links to
    every file descriptor (FD) currently held open by that process.
    <br><br>
    <b>FD 0: </b>Standard Input (stdin)<br>
    <b>FD 1: </b>Standard Output (stdout)<br>
    <b>FD 2: </b>Standard Error (stderr)
  </td>
</tr>

<tr>
  <td><code>/proc/PID/task</code></td>
  <td>
    The <code>/proc/[PID]/task</code> directory contains a subdirectory
    for every <b>thread</b> currently belonging to that process.
    <br><br>
    <b>Structure</b><br>
    Inside <code>/proc/[PID]/task</code>, you will see folders named
    with TIDs (Thread IDs).
    <ul>
      <li>
        For a single-threaded program, there is only one folder,
        and its TID will match the PID.
      </li>
      <li>
        For multi-threaded programs (e.g., using
        <code>pthread_create</code>), you will see multiple folders.
      </li>
    </ul>
  </td>
</tr>

<tr>
  <td><code>include/uapi/asm-generic/unistd.h</code></td>
  <td>
    Information about system calls.
  </td>
</tr>

<tr>
  <td><code>/proc/sys/vm/swappiness</code></td>
  <td>Linux decides <b>how aggressively</b> to use swap using a value called swampiness.<br>
    <ul>
	  <li><b>Lower it:</b></li><br>sudo sysctl vm.swappiness=10
	  <li><b>Make it permanent:</b></li><br>sudo nano /etc/sysctl.conf
	  <li><b>Add:</b></li><br>vm.swappiness=10
	  <li><b>This tells Linux:</b></li><br>“Use RAM first. Touch swap only when necessary.”
	</ul>
  </td>
</tr>

</table>

<h3>Flags: </h3>

<table>
  <tr>
    <th>Flag</th>
    <th>Use</th>
  </tr>

  <tr>
    <td><code>O_SYNC</code></td>
    <td>
      <b>O_SYNC</b> is a file status flag used with the
      <code>open()</code> system call to request
      <b>synchronous I/O</b>.
      <br><br>
      When you open a file with the <code>O_SYNC</code> flag,
      every <code>write()</code> operation becomes blocking.
      The system call returns only after:
      <ol>
        <li>
          The data has been physically written to the storage device
          (SSD/HDD).
        </li>
        <li>
          The file metadata (inode information such as modification
          time and file size) has also been updated on disk.
        </li>
      </ol>
    </td>
  </tr>

  <tr>
    <td><code>O_DSYNC</code></td>
    <td>
      <b>O_DSYNC</b> (Data Synchronous) is a performance-optimized
      version of <code>O_SYNC</code>.
      <br><br>
      While <code>O_SYNC</code> waits for both the
      <b>data</b> and the <b>metadata</b> to be written to disk,
      <code>O_DSYNC</code> waits only for the data itself.
      <br><br>
      <ul>
        <li>
          <b>O_SYNC:</b>
          "Don't return until the data and inode details are safe."
        </li>
        <li>
          <b>O_DSYNC:</b>
          "Don't return until the data is safe. Metadata updates can wait."
        </li>
      </ul>
    </td>
  </tr>

  <tr>
    <td><code>O_RSYNC</code></td>
    <td>
      <b>O_RSYNC</b> (Read Synchronous) provides synchronization
      guarantees for <code>read()</code> operations.
      <br><br>
      When used with <code>O_SYNC</code> or
      <code>O_DSYNC</code>, a <code>read()</code> call blocks
      until pending writes affecting that data are synchronized.
      <br><br>
      <ul>
        <li>
          <b>With O_DSYNC:</b>
          Read blocks until data and required metadata are synchronized.
        </li>
        <li>
          <b>With O_SYNC:</b>
          Read blocks until data and all metadata are synchronized.
        </li>
      </ul>
    </td>
  </tr>

  <tr>
    <td><code>O_DIRECT</code></td>
    <td>
      <b>O_DIRECT</b> is a Linux-specific <code>open()</code>
      flag used to bypass the kernel's <b>page cache</b>.
      <br><br>
      Data is transferred directly between the user-space buffer
      and the storage device using DMA (Direct Memory Access),
      without intermediate kernel buffering.
    </td>
  </tr>
</table>

<h3>Data structure: </h3>

<table>
  <tr>
    <th>Data structure / Macro / Function</th>
    <th>Type</th>
    <th>Header File</th>
    <th>Use</th>
  </tr>

  <tr>
    <td><code>vm_area_struct</code></td>
    <td>Structure</td>
    <td><code>include/linux/mm_types.h</code></td>
    <td>
      <code>vm_area_struct</code> is the fundamental structure used to manage a process's virtual memory.
      <br><br>
      <b>Key Components</b>
      <ul>
        <li><code>vm_start</code> and <code>vm_end</code> → Memory boundaries</li>
        <li><code>vm_page_prot</code> → Memory permissions</li>
        <li><code>vm_flags</code> → Region attributes</li>
        <li><code>vm_next</code> and <code>vm_prev</code> → Linked-list navigation</li>
        <li><code>vm_rb</code> → Red-Black tree node for fast lookup</li>
      </ul>
      Address belongs to VMA only if:
      <br>
      <code>vm_start &lt;= addr &lt; vm_end</code>
    </td>
  </tr>

  <tr>
    <td><code>mm_struct</code></td>
    <td>Structure</td>
    <td>-</td>
    <td>
      Describes the complete virtual address space of a process.
      <br><br>
      <b>Contains</b>
      <ul>
        <li><code>mmap</code> → Linked list of VMAs</li>
        <li><code>mm_rb</code> → Red-Black tree root</li>
        <li><code>pgd</code> → Page Global Directory</li>
        <li><code>start_code</code>, <code>end_code</code></li>
        <li><code>start_data</code>, <code>end_data</code></li>
        <li><code>start_brk</code>, <code>brk</code></li>
        <li><code>start_stack</code></li>
        <li><code>mm_users</code> → Shared-user counter</li>
      </ul>
    </td>
  </tr>

  <tr>
    <td><code>char *getenv(const char *name)</code></td>
    <td>Function</td>
    <td><code>stdlib.h</code></td>
    <td>
      Returns a pointer to the value of an environment variable.
    </td>
  </tr>

  <tr>
    <td><code>int putenv(char *string)</code></td>
    <td>Function</td>
    <td><code>stdlib.h</code></td>
    <td>
      Adds or modifies an environment variable.
    </td>
  </tr>

  <tr>
    <td>
      <code>int setenv(const char *name, const char *value, int overwrite)</code>
    </td>
    <td>Function</td>
    <td><code>stdlib.h</code></td>
    <td>
      Creates or updates an environment variable.
    </td>
  </tr>

  <tr>
    <td><code>int unsetenv(const char *name)</code></td>
    <td>Function</td>
    <td><code>stdlib.h</code></td>
    <td>
      Removes an environment variable.
    </td>
  </tr>

  <tr>
    <td><code>mtrace</code></td>
    <td>Function</td>
    <td><code>mcheck.h</code></td>
    <td>
      Tracks memory allocation calls to detect memory leaks and invalid frees.
    </td>
  </tr>

  <tr>
    <td><code>LD_PRELOAD</code></td>
    <td>Environment Variable</td>
    <td>-</td>
    <td>
      Forces the dynamic linker to load a specific shared library before others.
      Used for function interposition or hooking.
    </td>
  </tr>

  <tr>
    <td><code>alloca</code></td>
    <td>Function</td>
    <td><code>alloca.h</code></td>
    <td>
      Allocates memory directly on the stack frame instead of the heap.
    </td>
  </tr>

  <tr>
    <td><code>Utsname</code></td>
    <td>Structure</td>
    <td><code>sys/utsname.h</code></td>
    <td>
      Stores operating system identity information like hostname,
      kernel version, architecture, etc.
    </td>
  </tr>

  <tr>
    <td><code>getpwnam()</code></td>
    <td>Function</td>
    <td><code>&lt;pwd.h&gt;</code></td>
    <td>
      Retrieves user account information using username.
    </td>
  </tr>

  <tr>
    <td><code>struct dirent</code></td>
    <td>Structure</td>
    <td><code>&lt;dirent.h&gt;</code></td>
    <td>
      Represents a directory entry inside a directory stream.
    </td>
  </tr>

  <tr>
    <td><code>stat()</code></td>
    <td>Function / System Call</td>
    <td>
      <code>&lt;sys/stat.h&gt;</code><br>
      <code>&lt;sys/types.h&gt;</code><br>
      <code>&lt;unistd.h&gt;</code>
    </td>
    <td>
      Retrieves metadata information about a file.
    </td>
  </tr>

  <tr>
    <td><code>struct stat</code></td>
    <td>Structure</td>
    <td>
      <code>&lt;sys/types.h&gt;</code><br>
      <code>&lt;sys/stat.h&gt;</code><br>
      <code>&lt;unistd.h&gt;</code>
    </td>
    <td>
      Contains file metadata such as owner, size, inode, permissions, and timestamps.
    </td>
  </tr>

  <tr>
    <td>
      <code>size_t strcspn(const char *s, const char *reject)</code>
    </td>
    <td>Function</td>
    <td><code>&lt;string.h&gt;</code></td>
    <td>
      Returns the number of characters before the first matching rejected character.
    </td>
  </tr>

  <tr>
    <td><code>fsync(int fd)</code></td>
    <td>Function</td>
    <td><code>&lt;unistd.h&gt;</code></td>
    <td>
      Flushes file data and metadata to disk.
    </td>
  </tr>

  <tr>
    <td><code>fdatasync(int fd)</code></td>
    <td>Function</td>
    <td><code>&lt;unistd.h&gt;</code></td>
    <td>
      Flushes only file data and required metadata to disk.
    </td>
  </tr>

  <tr>
    <td><code>sync()</code></td>
    <td>Function</td>
    <td><code>&lt;unistd.h&gt;</code></td>
    <td>
      Flushes all pending filesystem buffers to disk.
    </td>
  </tr>

  <tr>
    <td>
      <code>int setvbuf(FILE *stream, char *buf, int mode, size_t size)</code>
    </td>
    <td>Function</td>
    <td><code>&lt;stdio.h&gt;</code></td>
    <td>
      Changes buffering mode of a file stream.
    </td>
  </tr>

  <tr>
    <td><code>void setbuf(FILE *stream, char *buf)</code></td>
    <td>Function</td>
    <td><code>&lt;stdio.h&gt;</code></td>
    <td>
      Simplified interface for controlling stream buffering.
    </td>
  </tr>

  <tr>
    <td>
      <code>void setbuffer(FILE *stream, char *buf, size_t size)</code>
    </td>
    <td>Function</td>
    <td><code>&lt;stdio.h&gt;</code></td>
    <td>
      Similar to <code>setbuf()</code> but allows custom buffer size.
    </td>
  </tr>

  <tr>
    <td><code>STDOUT_FILENO</code></td>
    <td>Constant</td>
    <td><code>&lt;unistd.h&gt;</code></td>
    <td>
      File descriptor constant for standard output.
    </td>
  </tr>

  <tr>
    <td><code>fileno(FILE *stream)</code></td>
    <td>Function</td>
    <td><code>&lt;stdio.h&gt;</code></td>
    <td>
      Returns the file descriptor associated with a FILE stream.
    </td>
  </tr>

  <tr>
    <td><code>fdopen(int fd, const char *mode)</code></td>
    <td>Function</td>
    <td><code>&lt;stdio.h&gt;</code></td>
    <td>
      Creates a FILE stream from an existing file descriptor.
    </td>
  </tr>
</table>

<h3>Abbreviation:</h3>
<table>
  <tr>
    <th>Abbreviation</th>
    <th>Description</th>
  </tr>
  
  <tr>
    <td><code>ISA</code></td>
    <td>Instruction Set Architecture</td>
  </tr>

  <tr>
    <td><code>OEM</code></td>
    <td>Original Equipment Manufacturers</td>
  </tr>

  <tr>
    <td><code>CPL</code></td>
    <td>Current Privilege Level</td>
  </tr>

  <tr>
    <td><code>ISR</code></td>
    <td>Interrupt service routine</td>
  </tr>
  
  <tr>
    <td><code>PTE</code></td>
    <td>Page Table Entry</td>
  </tr>

  <tr>
    <td><code>COW</code></td>
    <td>Copy-On-Write</td>
  </tr>

  <tr>
    <td><code>KSM</code></td>
    <td>Kernel Samepage Merging</td>
  </tr>

  <tr>
    <td><code>TM</code></td>
    <td>Transcendent Memory</td>
  </tr>

  <tr>
    <td><code>ASLR</code></td>
    <td>Address Space Layout Randomization</td>
  </tr>

  <tr>
    <td><code>BSS</code></td>
    <td>Block Started by Symbol</td>
  </tr>

  <tr>
    <td><code>LIFO</code></td>
    <td>Last-In-First-Out</td>
  </tr>

  <tr>
    <td><code>IP</code></td>
    <td>Instruction Pointer</td>
  </tr>

  <tr>
    <td><code>(D)DoS</code></td>
    <td>(Distributed) denial-of-service </td>
  </tr>

  <tr>
    <td><code>USB</code></td>
    <td>Universal Serial Bus</td>
  </tr>

  <tr>
    <td><code>HDMI</code></td>
    <td>High Definition Multimedia Interface</td>
  </tr>

 <tr>
  <td><code>API</code></td>
  <td>
    <b>Application Programming Interface</b>
  </td>
 </tr>

<tr>
  <td><code>IDT</code></td>
  <td>
    <b>Interrupt Descriptor Table</b>
  </td>
</tr>

<tr>
  <td><code>LDD</code></td>
  <td>
    <b>List Dynamic Dependency</b>
  </td>
</tr>

<tr>
  <td><code>fcntl</code></td>
  <td>
    <b>File Control</b>
  </td>
</tr>

<tr>
  <td><code>O_CLOEXEC</code></td>
  <td>
    <b>Close-on-Exec</b><br><br>
    It is a flag used when opening a file or setting its properties to
    ensure the file descriptor is automatically closed when the process
    performs an <code>exec()</code> call.
  </td>
</tr>

<tr>
  <td><code>NOCTTY</code></td>
  <td>
    <b>No Controlling TTY</b>
  </td>
</tr>

<tr>
  <td><code>a.out</code></td>
  <td>
    <b>Assembler Output</b>
  </td>
</tr>

<tr>
  <td><code>ELF</code></td>
  <td>
    <b>Executable and Linking Format</b>
  </td>
</tr>

<tr>
  <td><code>COFF</code></td>
  <td>
    <b>Common Object File Format</b>
  </td>
</tr>

<tr>
  <td><code>etext</code></td>
  <td>
    <b><mark>End of Text</b></mark><br>
    The first address after the program code (text segment).
  </td>
</tr>

<tr>
  <td><code>edata</code></td>
  <td>
    <b><mark>End of Data</b></mark></b><br><br>
    The first address after the initialized global/static variables (data segment).
  </td>
</tr>

<tr>
  <td><code>end</code></td>
  <td>
    <b><mark>End of BSS</mark></b><br><br>
    The first address after the uninitialized variables
    (bss segment). This is also the start of the Heap.
  </td>
</tr>

<tr>
  <td><code>PMMU</code></td>
  <td>
    <b>Paged Memory Management Unit</b><br><br>
    The PMMU translated each virtual memory address reference and advises
    the kernel of a page fault when a particular virtual memory address
    corresponds to a page that is not resident in RAM.
  </td>
</tr>

<tr>
  <td><code>PLT</code></td>
  <td>
    <b>Procedure Linkage Table</b><br><br>
    The PLT handles finding the real address of C library functions
    in RAM at runtime.
  </td>
</tr>

<tr>
  <td><code>lr</code></td>
  <td>
    <b>Link Register</b>
  </td>
</tr>

<tr>
  <td><code>NIS</code></td>
  <td>
    <b>Network Information Services</b>
  </td>
</tr>

<tr>
  <td><code>MBR</code></td>
  <td>
    <b>Master Boot Record</b><br><br>
    MBR is a legacy partitioning scheme located in the first sector
    (512 bytes) of a hard drive. It contains bootloader code and the
    partition table.
  </td>
</tr>

<tr>
  <td><code>GPT</code></td>
  <td>
    <b>GUID Partition Table</b><br><br>
    GPT is the modern partitioning standard that replaced MBR.
    <br><br>
    <b>Why GPT is better than MBR</b>
    <ul>
      <li>Supports disks larger than 2 TB.</li>
      <li>Allows many primary partitions.</li>
      <li>Stores backup partition tables for recovery.</li>
      <li>Uses CRC32 for integrity checking.</li>
    </ul>
    <b>Example</b><br>
    <code>gdisk -l /dev/nvme0n1</code>
  </td>
</tr>

<tr>
  <td><code>UEFI</code></td>
  <td>
    <b>Unified Extensible Firmware Interface</b><br><br>
    UEFI is modern firmware software that connects hardware to the OS
    and replaced BIOS.
    <br><br>
    <b>Advantages</b>
    <ul>
      <li>Fast booting</li>
      <li>Large drive support</li>
      <li>Secure Boot support</li>
      <li>Modern graphical interface</li>
    </ul>
    <b>Check UEFI Mode</b><br>
    <code>ls /sys/firmware/efi</code>
  </td>
</tr>

<tr>
  <td><code>BIOS</code></td>
  <td>
    Basic Input/Output System<br><br>
    <b>Legacy BIOS Boot Process</b>
    <ul>
      <li>BIOS searches for the MBR.</li>
      <li>The MBR contains bootloader code and partition table.</li>
      <li>BIOS loads the first sector into RAM and executes it.</li>
    </ul>
  </td>
</tr>

<tr>
  <td><code>TOCTOU</code></td>
  <td>
    <b>Time Of Check To Time Of Use</b><br><br>
    TOCTOU is a <b>race condition vulnerability</b> where: <br>
    <ol>
      <li>A program checks a condition (e.g., file permissions).</li>
      <li>Then later uses the <b>result of that check.</b></li>
      <li>But in between, <b>something changes.</b></li>
    </ol>
  </td>
</tr>

</table>

<h3>Linux File System: </h3><br>
<img width="720" height="954" alt="linux_filesystem" src="https://github.com/user-attachments/assets/5352d5f6-4f73-43f7-abbe-1b9cdbb9525f" />

<img width="720" height="480" alt="file_directory" src="https://github.com/user-attachments/assets/47d19431-b8c0-45c4-9381-049f6bc4e612" />

<h3>Questions:</h3>

<p style="font-size: 20px; color: red;">
  <b>Q: What's a core dump?</b>
</p>

<p>
  <b>Ans:</b> A core dump is a snapshot of certain dynamic regions (segments) of the process at the time it crashed (technically, it's a snapshot of minimally the data and stack segments). The core dump can be analyzed postmortem using debuggers such as GDB.
</p>

<p style="font-size: 20px; color: red;">
  <b>Q: How does the system know that this region is protected and what kind of protection it has?</b>
</p>

<p>
  <b>Ans:</b>These details are encoded into the Paging Table Entry (PTEs) for the process, and are checked by the MMU on every access!
</p>

<p style="font-size: 20px; color: red;">
  <b>Q: How dynamic library works?</b>
</p>

<p>
  <b>Ans:</b>
  <ol>
    <li><b>Program Startup.</b></li>
    	<b>When you run a dynamically linked executable:</b>
      <ul>
        <li> The kernel loads the executable's ELF header.</li>
        <li> It sees that the program is dynamically linked and hands control to the dynamic loader.</li>
      </ul>
    <li><b>Reading the ELF Headers</b></li>
      <b>The dynamic loader:</b>
      <ul>
        <li>Parses the ELF (Executable and Linkable Format) headers.</li>
        <li>Identifies all required shared libraries listed in the .dynamic section</li>
         <mark>readelf -d executable_name </mark> --> with this cmd you can see your elf is dependent on which all .so files.<br>OR<br><mark>ldd binary_name</mark>
      </ul>
    <li><b>Locating Libraries</b></li>
      <b>	It searches for each required library using:</b>
      <ul>
        <li><b>/etc/ld.so.cache:</b> A fast lookup cache.</li>
        <li><b>LD_LIBRARY_PATH: </b>Environment variable for custom paths.</li>
        <li><b>/etc/ld.so.conf:</b> Config file listing library directories.</li>
        <li><b>Default paths:</b> Like /lib, /usr/lib.</li>
      </ul>
    <li><b>Mapping Libraries into Memory</b></li>
      <b>Once found, each library is:</b>
      <ul>
        <li>Mapped into the process’s address space using mmap.</li>
        <li>The loader ensures that dependencies of libraries are also loaded.</li>
        <b><mark>e.g cat /proc/3393/maps | grep '.so' </b></mark>  --> 3393 is process pid.
          7f807a9000-7f807c8000 r-xp 00000000 103:23 2521    /usr/lib/libmnl.so.0.2.0
        <li>7f807a9000-7f807c8000: Start and end addresses of the memory region.</li>
        <li><b>r-xp:</b> Permissions:</li>
        <li><b>r:</b> readable</li>
        <li><b>w:</b>writable</li>
        <li><b>x:</b>executable</li>
        <li><b>p:</b>private (copy-on-write)</li>
        <li><b>00000000:</b>Offset into the file.</li>
        <li><b>103:23:</b>Device ID (major:minor).</li>
        <li><b>2521:</b>Inode number.</li>
        <li><b>/usr/lib/libmnl.so.0.2.0:</b>Path to the shared library.</li>
      </ul>
    <li><b>Relocation and Symbol Resolution</b></li>
      <b>The loader:</b>
      <ul>
        <li>Resolves symbol references (e.g., function names) using the Global Offset Table (GOT) and Procedure Linkage Table (PLT).</li>
        <li>Applies relocations so that function calls and variable accesses point to the correct memory addresses.</li>
      </ul>
    <li><b>Calling Initialization Functions</b></li>
        <b>Before handing control to main():</b>
        <ul>
          <li>The loader calls any initialization routines in the libraries (like __init functions or constructors in C++).</li>
        </ul>
    <li><b>Execution Begins</b></li>
        <ul>
          <li>Finally, control is passed to the program’s main() function, and execution begins with all libraries loaded and ready.</li>
        </ul>
  </ol>
</p>

<p style="font-size: 20px; color: red;">
  <b>Q: What is diff between cmd > /dev/null and cmd > /dev/null 2>&1 ?</b>
</p>

<p>
  <b>Ans:</b>
  <ul>
    <li>/dev/null hides only stdout.</li>
    <li>/dev/null 2>&1 hides both stdout and stderr</li>
  </ul>
  </p>

  <p style="font-size: 20px; color: red;">
  <b>Q: How cmd > /dev/null 2>&1 works?</b>
</p>

<p>
  <b>Ans:</b>
  <ul>
    <li><b>/dev/null: </b> Redirects stdout (file descriptor 1) of cmd to /dev/null (the “black hole”).</li>
    <li><b>2>&1: </b>Redirects stderr (file descriptor 2) to where stdout is currently going. Since you already sent stdout to /dev/null,  both stdout and stderr are suppressed.</li>
  </ul>
</p>

<p style="font-size: 20px; color: red;">
  <b>Q: What is sysret?</b>
</p>

<p>
  <b>Ans:</b><mark>sysret:</mark>
  The sysret instruction is the high-speed hardware mechanism used in x86-64 systems to return from a system call (CPL 0) to user space (CPL 3).
  <b>Key Operations of sysret: </b><br>When the kernel executes sysret, the CPU performs the following actions in a single atomic step:
  <ul>
    <li><b>Restores Instruction Pointer: </b>It loads the next instruction address to execute (RIP) directly from the RCX register.</li>
    <li><b>Restores Processor Flags: </b>It restores the system flags (RFLAGS) from the R11 register.</li>
    <li><b>Switches Privilege Level: </b>It changes the CPU's current privilege level from Ring 0 (Kernel) back to Ring 3 (User).</li>
    <li><b>Updates Segment Selectors: </b>It loads the Code Segment (CS) and Stack Segment (SS) registers with fixed values derived from the <b> IA32_STAR Model-Specific Register(MSR)</b>.
</li>
  </ul>
</p>

<p style="font-size: 20px; color: red;">
  <b>Q: How kernel checks the page access belongs to a memory region the process is allowed to use?</b>
</p>

<p>
  <b>Ans:</b>When a <b>Page Fault</b> occurs (because the PTE is missing or invalid), the kernel doesn't immediately crash the program with a SIGSEGV.<br>
  Instead, it consults a secondary, higher-level map called the <b>Virtual Memory Areas (VMAs).</b><br>
  While the <b>Page Table</b> is used by the Hardware (CPU), the <b>VMA list</b> is used by the <b>Software (Kernel)</b> to know what the memory should look like.<br>
  When a process tries to access memory, the kernel validates it using two layers: <br>
  the <b>Page Table (Hardware level)</b> and the VMA (Software level). Here is the summary of how it checks for a "legal" access:
  <ul>
    <li><b>The Trigger: </b>The CPU tries to translate a virtual address using the <b>Page Table Entry (PTE)</b>.<br>
      If the PTE is missing or has incorrect permissions, a <b>Page Fault</b> is triggered, handing control to the kernel. The Linux Kernel - Memory Management.
    </li>
    <li><b>The VMA Lookup: </b> The kernel searches the process’s <b>Virtual Memory Areas (VMAs)</b><br>
      (a list of "allowed" memory regions like text, data, and stack) to see if the address falls within any valid range. The proc(5) man page -<b>/proc/[pid]/maps</b>
    </li>
    <li><b>Permission Verification: </b>If a VMA is found, the kernel compares the requested action (Read, Write, or Execute)<br>
      against the <b>VMA's permissions</b> (e.g., trying to write to a read-only text segment).</li>
    <li><b>The SIGSEGV Decision: </b></li>
      <ol>
        <li><b>Invalid: </b>If the address is not in any VMA, or if the action violates VMA permissions, the kernel sends a <b>SIGSEGV.</b></li>
        <li><b>Valid: </b>If the address is in a VMA and the action is allowed, the kernel fixes the PTE<br>
          (by loading data from disk or allocating RAM) and lets the program continue. GNU C Library - Signal Handling</li>
      </ol>
    <li>We can see VMA detail in <b>/proc/[PID]/maps</b> file.</li>
  </ul>
</p>

