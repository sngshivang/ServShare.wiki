Hi folks!
I am not sure you might be aware of what the app is or what it does. In a nutshell, it's a simple file sharing app based on java sockets and that is not even the most exciting feature. You don't need to have the app on the client side instead a web browser would suffice. 

THE ISSUE- CLIENT TO HOST TRANSMISSION
The main pain point of this project was the RFC 1867 Multipart form implementation. Now, you would be thinking, why should you make your own when you already have Apache Commons File Upload, Servlet 3.0, etc. 

The implementation has to work on BufferedInputStream of Java. Servlets are not an option as they are very difficult to implement inside the android application. 

My own implementation suffers from file corruption problem due to additional dirty byte write of about 1400 on certain communication medium. The code will soon be available on GitHub and you can try to fix it yourself alongside me. But, for the record, I would like to state that RFC 1867 is a VERY COMPLICATED mechanism you must take specific care to read the proper documentation and implement what is required properly. 

Good Luck! 