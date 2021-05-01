![Flow Chart](https://drive.google.com/file/d/1iNM3R0PBNxYOoYJQUyYk5BssOX0WKTbC/view?usp=sharing)

 ### Project name

    START 
   (Type of project - National highway project)

  Here 2 type of projects exists.

  `1. New project`    `2. Already Existing project`

   **1. NEW project**
 
   `The project contains 2 types of contract`

    1. Engineering and procurement contract  2. Bill of quantities contract 
       
       1. Engineering and Procurement Project contract
      
          An Engineering and Procurement Project contract is a lumpsum amount project in which the execution schedule is differentiated in percentages. 
          For example (The Total cost of the Personal computer is Rs.1000, where Personal computer consists of parts which is scheduled in following way 
          1. After installing monitor - 10% amount - Rs.100, After installing keyboard- 5% amount - Rs.50, after installing mouse-5% amount - Rs.50, 
          after installing Central processing unit- 80% amount - Rs. 800).

          Here user have 2 options 
          1. Convert the contract into Bill of Quantities contract or else
          2. Continue with the Engineering and Procurement contract

       2. BOQ Project - Selection will execute in Main Content 

         A Bill of Quantities contract is item rate contract in which the whole project is divided into items with fixed quantities and all items are 
         assigned with fixed rates. 
         For Example (The Personal computer is divided in various parts
         SNo    Part          unit   Quantity    Rate     Amount(Quantity x rate)
         1.  Monitor          No's       1.0     Rs.80     Rs.80
         2.  Keyboard         No's       1.0     Rs.40     Rs.40
         3.  Mouse            No's       1.0     Rs.40     Rs.40
         4.  Central 
             processing       No's       1.0     Rs.700    Rs.700
             unit
         5.  Cable's          No's       5.0     Rs.5      Rs.25
         6.  Installation     Lumpsum    1.0     Rs.115    Rs.115

                                    Total Cost of Project  Rs.1000 )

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

