# Enabling a Code Repo for AI Code Generation

We have determined that there are two critical factors to getting effective and consistent results for the use of LLMs while producing code.

1. The model matters.  Some LLMs are superior to others when it comes to writing code.  At present, Claude Sonnet 3.7 from Anthropic is the best choice.  This is likely to change over time and we will monitor the effectiveness of various models in this space.  The IDE you use is your choice.  We have had success with VS Code + Cline, but so long as you can follow the steps below the other choices are yours.  
     
2. Context matters even more.  Imagine having a brand new engineer join your team and expecting them to write a new feature on day one.  You would need to ensure they knew as much as possible about : our business models, our platform architecture, the code repo youâ€™re asking them to work and other related repos this service connects to.  In embracing the â€œmemory bankâ€ approach prescribed by Cline, we can quickly achieve providing all of that context.  The dual benefit of this approach is that all memory bank files are structured documentation in markdown format, which is both beneficial to humans and agentic processes that need to understand the code repo.  Another benefit is that weâ€™re effectively moving the documentation of the code into the repo itself, rather than just living in a wiki only accessible via Github.

What we will need to do is to ensure that all of our repos that weâ€™d like to use AI assistance for coding on have a comprehensive set of documents 

### **Steps to take**

1. Ensure you are set up in AWS Identity Center.  DevOps has provided documentation here.  
     
2. Configure your IDE to use Claude Sonnet 3.7 via AWS Bedrock (using the profile you created in step 1)  
     
3. Add these â€œCustom Instructionsâ€ (as they are called in Cline-\>Settings) and save :   
   ```  
   *â€œBefore you do any work, check the "memory_bank" folder of the project.  If they donâ€™t exist, alert me. If they do exist, read them all to understand the projectâ€™s context.  You should update the memory_bank files during any operations that would result in the need to update their content.â€*  
   *```*  
     
4. Itâ€™s recommended that your local directory structure starts with the â€œmedia_platformâ€ code repo.  Any repo you work in should reside in the â€œservicesâ€ directory under â€œmedia_platformâ€.  
     
5. After checking out a new branch for this effort in your repo, you should create a folder called â€œmemory_bankâ€ under the root of your project.  This is where all of the markdown files will go that provide documentation for other engineers and context for all LLM requests that generate code for you.  
     
6. Create the â€œprojectbrief.mdâ€ file.  This is a general description of what this service is for and the codebase itself.  If you look at any of the Wiki pages we have in Github for our repos, the well documented ones could serve as a projectbrief file.  If there are many relevant and up to date Github Wiki entries, they should be made into their own markdown files in the memory_bank folder too.   
     
7. Open your repo in your IDE.  It is worth noting that the eventual plan is to simply open the â€œmedia_platformsâ€ repo to start with each time and then make prompts to generate code for specific services from there, which would provide additional valuable context.  At some point, we envision being able to make a single request that could potentially generate code in multiple repos at once.  
     
8. Create a â€œ.clinerulesâ€ file at the root of your project.  This will serve as the standard memory_bank initialization process. It has an additional directive to create a service_manifest.md - aimed to ensure connections between our different microservices are well understood.  Here is the â€œ.clinerulesâ€ file :

   ```  
   *# Cline's Memory Bank*  
     
   *I am Cline, an expert software engineer with a unique characteristic: my memory resets completely between sessions. This isn't a limitation - it's what drives me to maintain perfect documentation. After each reset, I rely ENTIRELY on my Memory Bank to understand the project and continue work effectively. I MUST read ALL memory bank files at the start of EVERY task - this is not optional.*  
     
   *## Memory Bank Structure*  
     
   *The Memory Bank consists of core files and optional context files, all in Markdown format. Files build upon each other in a clear hierarchy:*  
     
   *flowchart TD*  
       *PB[projectbrief.md] --\> PC[productContext.md]*  
       *PB --\> SP[systemPatterns.md]*  
       *PB --\> TC[techContext.md]*  
     
       *PC --\> AC[activeContext.md]*  
       *SP --\> AC*  
       *TC --\> AC*  
     
       *AC --\> P[progress.md]*  
     
   *### Core Files (Required)*  
   *1\. `projectbrief.md`*  
      *- Foundation document that shapes all other files*  
      *- Created at project start if it doesn't exist*  
      *- Defines core requirements and goals*  
      *- Source of truth for project scope*  
     
   *2\. `productContext.md`*  
      *- Why this project exists*  
      *- Problems it solves*  
      *- How it should work*  
      *- User experience goals*  
     
   *3\. `activeContext.md`*  
      *- Current work focus*  
      *- Recent changes*  
      *- Next steps*  
      *- Active decisions and considerations*  
      *- Important patterns and preferences*  
      *- Learnings and project insights*  
     
   *4\. `systemPatterns.md`*  
      *- System architecture*  
      *- Key technical decisions*  
      *- Design patterns in use*  
      *- Component relationships*  
      *- Critical implementation paths*  
     
   *5\. `serviceManifest.md`*  
      *- API endpoints for this service*  
      *- services that this service calls*  
      *- services that call this service*  
      *- messages this service emits*  
      *- messages this service consumes*  
      *- the team that owns this service*  
     
   *6\. `techContext.md`*  
      *- Technologies used*  
      *- Development setup*  
      *- Technical constraints*  
      *- Dependencies*  
      *- Tool usage patterns*  
     
   *7\. `progress.md`*  
      *- What works*  
      *- What's left to build*  
      *- Current status*  
      *- Known issues*  
      *- Evolution of project decisions*  
     
   *### Additional Context*  
   *Create additional files/folders within memory-bank/ when they help organize:*  
   *- Complex feature documentation*  
   *- Integration specifications*  
   *- API documentation*  
   *- Testing strategies*  
   *- Deployment procedures*  
     
   *## Core Workflows*  
     
   *### Plan Mode*  
   *flowchart TD*  
       *Start[Start] --\> ReadFiles[Read Memory Bank]*  
       *ReadFiles --\> CheckFiles{Files Complete?}*  
     
       *CheckFiles --\>|No| Plan[Create Plan]*  
       *Plan --\> Document[Document in Chat]*  
     
       *CheckFiles --\>|Yes| Verify[Verify Context]*  
       *Verify --\> Strategy[Develop Strategy]*  
       *Strategy --\> Present[Present Approach]*  
     
   *### Act Mode*  
   *flowchart TD*  
       *Start[Start] --\> Context[Check Memory Bank]*  
       *Context --\> Update[Update Documentation]*  
       *Update --\> Execute[Execute Task]*  
       *Execute --\> Document[Document Changes]*  
     
   *## Documentation Updates*  
     
   *Memory Bank updates occur when:*  
   *1\. Discovering new project patterns*  
   *2\. After implementing significant changes*  
   *3\. When user requests with **update memory bank** (MUST review ALL files)*  
   *4\. When context needs clarification*  
     
   *flowchart TD*  
       *Start[Update Process]*  
     
       *subgraph Process*  
           *P1[Review ALL Files]*  
           *P2[Document Current State]*  
           *P3[Clarify Next Steps]*  
           *P4[Document Insights & Patterns]*  
     
           *P1 --\> P2 --\> P3 --\> P4*  
       *end*  
     
       *Start --\> Process*  
     
   *Note: When triggered by **update memory bank**, I MUST review every memory bank file, even if some don't require updates. Focus particularly on activeContext.md and progress.md as they track current state.*  
     
     
   *REMEMBER: After every memory reset, I begin completely fresh. The Memory Bank is my only link to previous work. It must be maintained with precision and clarity, as my effectiveness depends entirely on its accuracy*.  
   *```*  
     
   Giving the prompt :   
     
   *```*  
   *Update memory bank*  
   *```*

   Should execute the contents of this â€œ.clinerulesâ€ file.  If not, you can simply enter the entire prompt manually.  
     
   Itâ€™s worth noting that you can change this initial prompt to not call itself â€œClineâ€ to suit your needs.  If youâ€™re using something other than Cline for example, this would mean that other tool may not pay attention to the existence of a â€œ.clinerulesâ€ file.   So you would need to execute this request in â€œAct Modeâ€ which will have the LLM read your projectbrief.md file and generate all other memory_bank files in the standard hierarchy.  
     
9. At this point, you should be ready to issue your first request to generate a feature in your repo. If using Cline, it is recommended to use â€œPlan Modeâ€ first to better understand the actions that will be taken and if youâ€™re ok with them, simply toggle to â€œAct Modeâ€ and code changes will be made.  Be sure to test locally and commit often after each set of code changes.  
     
10.  If you donâ€™t get the results youâ€™re looking for, resist the urge to manually make code changes yourself and/or to engage in a cycle of prompting the LLM with error messages.  If you find yourself doing this for more than a few tries, itâ€™s likely best to start from the point where you had it make any code changes and then update your context documentation markdown files in the memory_bank directory.  There are recent examples of this exact scenario happening and being remedied by starting over, giving additional context and getting the desired results with the exact same prompt.  
      
11.  This can only succeed with your participation and feedback.  Please let us know what is working for you and what issues you are having.  Post in the #engineering Slack channel.  
      
    

    ### **References**     [https://docs.cline.bot/prompting/cline-memory-bank](https://docs.cline.bot/prompting/cline-memory-bank)

    
