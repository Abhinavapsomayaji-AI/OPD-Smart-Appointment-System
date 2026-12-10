# Smart Appointment System for OPD and Medical sector #

## Inspiration✨: 

I got this idea because my father is a doctor and sometimes his OP appointments are overlapping with his surgeries, his free time, etc. Then later I also realized that most of the doctors and patients face this problem of not proper communication or coordination between the doctor and the patient. So, I have decided to make a system where there will be a proper coordinated communication between a doctor and the patient. I want to create an app where it acts as a platform for the whole hospital or a department where the app would know the doctors' every day schedule but for now I made a small website using streamlit. When I have enough resources I will try to make an app for this.   

## Tech Stack⚒️:

**Python:** Like most of my projects this is built by using python as the main programming language as it is powerful tool, easy to spot errors, can be easily run through windows and it is cost effective

**Streamlit:** Of course for patients and doctors to interact with each other there should be a common platform where they can communicate or send information to each other.So, I used streamlit to do this task for now as it can be easily run through python and make a good basic model for the website  

## Website Architecture🏛️:

In the website there are two portals one patient portal and other the doctor portal(in real application of this the people will have designated portal to them and they cannot view the other portal. This option of switching is only here for reference)

### **The Patient Portal:**
This is where the patient fills in all the details of their main problem, at what time can visit the doctor for OPD, etc 

![OPD_preview](Patient_Portal.png)

<ins> **Main Components:** </ins>

**The Main details section:** </br>
This is the part where the patient enters their personal details like name, age, and gender. As well as the time they were able to visit and the doctor they are willing to visit (Note:The system already knows when the doctor is available for OP and only gives those timings ).

**The Medical Background Section:** 

This is the section where the patient fills in the details regarding the problems they are facing and their past medical history like past surgeries, diseases they have,etc. These details directly go to the doctor where he/she can view the details through their portal and get the concise idea of what patient is facing before they even see the patient physically.


**The Confirmation:** After the patient is done filling in their details and medical information, they can click "Confirm Appointment" and their appointment will immediately be booked and their details sent to the doctor portal.

**Generate Random medical history:** Just a utility feature that generates random medical history for the convenience of anyone reviewing this prototype; this would not be present in a production build.


### **The Doctor Portal:** </br>
This the part where the doctor can view when his/her appointment with the patient is scheduled and view the details about the patient before even meeting the patient. 

![OPD_preview](Doctor_Portal.png)

<ins> **Main Components:** </ins>

**Schedule Overview Section:** </br>
Real-time table displaying all available and booked time slots for the doctor to see their OP schedule clearly.

**Incoming Patient AI Summaries:** </br>
This is where the doctor can view structured patient profiles, chief complaints, medical history, and an AI-generated clinical briefing for quick look before consultation. In the above image a reference is shown for review. 

## Workflow 🔃:

The system operates in dual portal manner.

### Patient Intake and filling necessary information:

The patient opens the portal and fills in the personal details and chooses the prefered the doctor and timings(which are given by the sytem according to the doctor's available time) and fill in the problem they are suffering(so that doctor will have inital understanding of what they are suffering with). The moment when they press "Confirm Appointment" the information given will be synthesized into a structured clinical briefing by automated offline generator which can be viewed in the doctor portal.

### Doctor Schedule & Review:

In the doctor portal, there is a view real-time schedule overview showing booked versus available time slots and also incoming patient's submissions are made into collapsible expanders, and AI clinical briefing for pre-consultation assessing the patient before meeting the patient physically.


A GIF of the appointment process and overall view:

![OPD_preview](appointment.gif)

## Future Improvements 📈:

My main goal for the future of this project is to make the appointment system convenient enough that patients can just walk into the clinic or the hospital without needing to meet any front-desk personnel, and directly get their consultation done. At the same time make sure doctors won't have to constantly check schedules or manually postpone appointments. As the current model is too basic, here are a few improvements I have in mind: 

**Automated Symptom Triage and Specialist Routing** </br> Of course the section to select the preferred doctor doesn't help much as the patient themself might not know the complete problem they are facing and if they select the wrong specialist it may lead to more delays transferring them to the proper specialist. So I would like to add a feature where, when the patient enters the issue they are facing and fills in details like past surgeries an AI model automatically diagnoses the problem and if it is very small problem it gives general wellness/self-care guidance and if a doctor appointment is required then it automatically assigns the doctor and gives the time-slots which the patient can choose from. 

**Improving User Interface:** </br> Improving the overall experience of the user while using the app. Adding things like AI voice assistants, Audio assistants and also instructions/important things to remember or take before visiting the consultant.  


## How to Run Locally 💻:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Abhinavapsomayaji-AI/OPD-Smart-Appointment-System.git
   cd OPD-Smart-Appointment-System
   pip install streamlit pandas
   streamlit run appointment_app.py





 


























