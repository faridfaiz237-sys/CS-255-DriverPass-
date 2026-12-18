# CS-255 System Analysis and Design: DriverPass Project

This repository holds my work from CS-255 System Analysis and Design at Southern New Hampshire University:

- **CS-255 Project One - Business Requirements Document.docx**: the business requirements document from Project One.
- **CS-255 Project Two - System Design Document.docx**: the system design document from Project Two.

## Reflection

### Briefly summarize the DriverPass project. Who was the client? What type of system did they want you to design?

The client was DriverPass, a driver training company owned by Liam, with Ian as the IT officer. Liam noticed that more than 65% of people taking the DMV driving test were failing, mostly because they only studied old practice tests. DriverPass wanted an online system to help students prepare better. Students would be able to register, choose a training package, book and manage two-hour driving lessons with an instructor, take online practice tests, and track their progress. The system also needed tools for the staff: the secretary books lessons for customers who call in, Liam can disable packages and view reports of every change, and Ian can manage accounts and security. The system also had to connect with the DMV for rule and question updates. My job was to gather the requirements in a business requirements document and then design the system with UML diagrams and technical requirements in a system design document.

### What did you do particularly well?

I think I did a good job of turning the interview into clear, specific requirements. I tied each functional requirement back to something Liam or Ian actually asked for, such as tracking who made each booking change, preventing driver and car double-booking, and letting Liam disable packages. In the design document, I'm also proud of how well the diagrams connect. The use case diagram, the two activity diagrams, the sequence diagram, and the class diagram all describe the same booking and registration process from different angles, so a developer could follow the design from start to finish. I also put a lot of detail into security, including encryption, payment tokens, role-based access, account lockouts, and activity logging, since the system stores students' personal and payment information.

### If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I would revise the Gantt chart in the business requirements document. My instructor pointed out that it gave a clear timeline but didn't show task dependencies or the critical path clearly enough, and the exact dates weren't easy to read. To improve it, I would add dependency arrows between tasks that must happen in order, highlight the critical path so the most time-sensitive tasks stand out, and show exact start and end dates on each task. That would make the schedule much more useful for planning and managing resources.

### How did you interpret the user's needs and implement them into your system design? Why is it so important to consider the user's needs when designing?

I started by reading the interview transcript closely and listing everything each user needed to do: students, the secretary, Liam, Ian, and the instructors. I turned those needs into functional and nonfunctional requirements in Project One. Then, in Project Two, I made each need part of the design. For example, Liam's worry about scheduling conflicts became an availability check in the activity and sequence diagrams. His request to know who changed a reservation became an ActivityLog class. His sketch of the student dashboard shaped the attributes in the Student class. Considering the user's needs is important because a system can work perfectly from a technical point of view and still fail if it doesn't solve the client's real problem. If users find a system confusing or missing what they need, they won't use it, and the project will have wasted time and money.

### How do you approach designing software? What techniques or strategies would you use in the future to analyze and design a system?

I approach software design by first fully understanding the problem and the people involved before thinking about technical details. In the future, I would keep using interviews and careful review of client materials to gather requirements, then separate them into functional and nonfunctional requirements. I would use UML diagrams to model the system from different views: use case diagrams for who does what, activity and sequence diagrams for how processes work, and class diagrams for the data structure. I would also use a blended approach that combines process and object modeling, since each one shows things the other misses. Finally, I've learned to treat design as an iterative process: checking my work against the client's needs, getting feedback, and keeping the documentation clear and up to date so developers can build and maintain the system without guessing.
