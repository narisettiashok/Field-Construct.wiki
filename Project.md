![Flow Chart](https://drive.google.com/file/d/1iNM3R0PBNxYOoYJQUyYk5BssOX0WKTbC/view?usp=sharing)

## 1. Side Nav
 ### * Listed of Project with Tree structure 
  ### 1. Project 1 name - **create a component**.
   **Project Details** - `create a component`

    1. Physical - `create a component`

      1. Daily progress report - `create a component`
        * Daily Progress report details - `create a component`
        * Daily progress report graph - `create a component`

      2. Monthly progress report - `create a component`
        * Monthly Progress report details - `create a component`
        * Monthly progress report graph - `create a component`

      3. Yearly progress report - `create a component`
        * Monthly Progress report details - `create a component`
        * Monthly progress report graph - `create a component`

    2. Financial - `create a component`

      1. Billing details - `create a component`
      2. Turn over details along with the graph - `create a component`
      3. Billing vs workdone comparison along with the chart - `create a component`
     
  ### 2. Project 2 name
     * above component is reused and sequence continues with input data 
  ### 3. Project 3 name
     * above component is reused and sequence continues with input data
## 2. Main Content

 ### After adding a Project (ex:- Project name 1)

     Following options arise for user to choose

   **1. NEW project** - `create a component` - If user choose 

       1. EPC project - Selection will execute and ask user to choose any 1 below

        * Convert to EPC project to BOQ project

          * User is taken to predefined template to get the Inputs of the project 

        * Continue with the EPC project

          * User is taken to predefined template to get the Inputs of the project

       2. BOQ Project - Selection will execute in Main Content 

         * User is taken to predefined template to get the Inputs of the project 

   **2. EXISTING** - `create a component` - If user choose 

       1. EPC project - Selection will execute and ask user to choose any 1 below

        * Convert to EPC project to BOQ project

          * User is taken to predefined template to get the Inputs of the project
          * User is taken to predefined template to get the Inputs of already completed project data. 
 
        * Continue with the EPC project

          * User is taken to predefined template to get the Inputs of the project
          * User is taken to predefined template to get the inputs of already completed project data.

       2. BOQ Project - Selection will execute in Main Content 

         * User is taken to predefined template to get the Inputs of the project
         * User is taken to predefined template to get the already completed project data.

  ### Project details 

   `After getting all the inputs from the user it should update in the project details`

   **1. Physical**

     1. Daily progress report
 
        * Daily progress report details 

          * input data in predefined template for daily workdone report
          * Get everyday input data and consolidate in single page workdone abstract

        * Daily progress report graph - Form a graph which show the everyday input data (Graph should be of workdone vs day)

     2. Monthly progress report

        * Monthly progress report details - Consolidate everyday input data in a month and a monthly workdone report
        * Monthly progress report graph - Form a graph monthly workdone report vs month

     3. Yearly progress report
        
        * Yearly progress report details - Consolidate every month workdone data and form yearly workdone report
        * Yearly progress report graph - Form a graph yearly workdone report vs year


   **2. Financial**

      1. Billing details - 

        * Get Inputs from user in predefined template for the Running Account bill.
        * Billed Abstract - Consolidate all running account bills in single abstract

      2. Turn over details along with the graph

        * Financial turn over(Gross billed amount) details from (March to march) along with the graph (turvover amount vs year)

      3. Billing vs workdone comparison along with the chart 

       * Comparison chart physical workdone amount vs billed amount along with the graph

