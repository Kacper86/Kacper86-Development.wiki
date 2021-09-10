# How to find out which application is using specific port in Windows

https://veerasundar.com/blog/how-to-check-which-application-is-using-which-port

Sample commands:

Find PID of an application:

`netstat -aon | findstr 51005`

Find the application name by PID:

`tasklist | findstr 4012`

Kill that application:
`taskkill /F /PID 4012`