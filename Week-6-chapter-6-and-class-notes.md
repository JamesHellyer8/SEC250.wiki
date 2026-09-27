**Application and web security section:**

:Security encompasses physical infrastructure, hardware, networks, software, tools, and human personnel.   
Securing software and networks is the most difficult aspect of system security due to the vast number of potential vulnerabilities.   

:Common software vulnerabilities include misconfiguration, unvalidated inputs, coding defects, man-in-the-middle attacks, session hijacking, weak passwords/encryption, SQL injection, and buffer overflows.   

:Historically, organizations have lagged behind in the race to defend against software and web application attacks.   

<img width="608" height="608" alt="image" src="https://github.com/user-attachments/assets/ce16dc21-f5ff-4718-87a4-1587b2b23cbe" />


**Completeness of Inputs: **

:Applications must collect all necessary master and transaction data to prevent stalled transactions or business impact. Errors here usually stem from ineffective database design or poor input validation.   

:Correctness of Inputs: All critical data must be validated for accuracy to maintain database integrity. This can be achieved through bound checks, tolerance checks, and secondary verification.   

:Completeness of Processing: Systems must verify that processing is fully completed. If interrupted, partially completed transactions must be reversed and redone to maintain data integrity.   

:Correctness of Processing: Processing logic and algorithms must be entirely accurate. Flaws can lead to severe consequences, such as incorrect medical dosages or wrong banking calculations.  

ritical updates must be verified for accuracy to avoid detrimental mistakes. 


<img width="492" height="544" alt="image" src="https://github.com/user-attachments/assets/24a0db10-de20-41e2-9c17-e807de1c71d5" />


**Secure Design and Development Life Cycle (SDLC)**

:A strong, well-defined SDLC is essential for organizations developing critical applications.   Significant time must be dedicated to the initial phases (Requirements Gathering, Architecture & Design) to thoroughly understand both functional and non-functional requirements.   

Strong risk assessments should be conducted at each phase to implement necessary risk mitigation and controls.   

:Testing must be rigorous across all development phases, including Unit, System, Integrated, and Regression testing. 


:Apply the Least Privilege Principle for assigning access rights and roles.   


**Configuration Issues: **



Web server vulnerabilities

:Common vulnerabilities include leaving default users and permissions unchanged, failing to remove sample files and scripts, and leaving default configurations (like debug functions) unchanged.   

:System Weaknesses: Improper directory permissions and unpatched software/OS security loopholes frequently expose servers to attacks.    