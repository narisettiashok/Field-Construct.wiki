![Flow Chart](https://drive.google.com/file/d/1iNM3R0PBNxYOoYJQUyYk5BssOX0WKTbC/view?usp=sharing)

 ### Project name

    START 
   (Type of project - National highway project)

  Here 2 type of projects exists.

  `1. New project`    `2. Already Existing/Running project`

   **1. NEW project** - _If YES_
    
   `The project contains 2 types of contract`

    1. Engineering procurement and construction contract  2. Bill of quantities contract 
       
       1. Engineering Procurement and construction contract - _If YES_
      
          An Engineering Procurement and construction Project contract is a lumpsum amount project in which the execution schedule is differentiated in 
          percentages. 
          For example (The Total cost of the Personal computer is Rs.1000, where Personal computer consists of parts which is scheduled in following way 
          1. After installing monitor - 10% amount - Rs.100, After installing keyboard- 5% amount - Rs.50, after installing mouse-5% amount - Rs.50, 
          after installing Central processing unit- 80% amount - Rs. 800).

          In this contract there are 2 options
 
          1. Convert the contract into Bill of Quantities contract (Here we convert whole engineering procurement and construction contract into bill of 
             quantities) or else - _If YES_
          2. Continue with the Engineering Procurement and construction contract - _If NO_

       2. Bill of quantities contract - _If YES_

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

                                    Total Cost of Project  Rs.1000).

     `After selecting any 1 option of above mentioned contracts next it leads to project scheduling`

   **2. EXISTING/RUNNING  project** - _If YES_

      `The project contains 2 types of contract`

       1. Engineering Procurement and construction contract - _If YES_
   
          In this contract there are 2 options
 
          1. Convert the contract into Bill of Quantities contract (Here we convert whole engineering procurement and construction contract into bill of 
             quantities) or else - _If YES_
          2. Continue with the Engineering and Procurement contract - _If NO_

       2. Bill of quantities contract - _If YES_

      `After selecting any 1 option of above mentioned contracts next it is project scheduling`

     `Since it is already existing project, get inputs of the project from predefined template`

 **After selecting any of 1 of two types of projects i.e., 1. New project, 2. Existing/Running project**
     
   `Get the inputs for the project in predefined template which include`

     * Project name, start date of project, end date of project, cost of the project, duration of the project.  
 
  ### Project details 

   `After getting all the inputs from the user it should update in the project details`
    
    Generally any project is classified into 2 states. 1. Physical 2. Financial


   **1. Physical**
 
      Physical status of project consists of mainly work done reports. The quantities executed, milestones achieved, percentage of project completed.

     1. Daily progress report
 
        * Daily progress report details 

          * Every day work done details are entered in form of inputs in predefined templates.
          * Get everyday work done input data and consolidate in single page abstract, to get the work done details in a day from project. There may be 
            different project site locations, various items involved. All the data is consolidated date wise and use that data to form monthly and yearly 
            progress reports.

          * Daily progress report graph - Form a graph which show the everyday work done data (Graph should be of work done vs day)

     2. Monthly progress report

        * Monthly progress report details - Consolidate everyday input work done data from daily progress reports date wise in a month and form a monthly 
          work done report
        * Monthly progress report graph - Form a graph monthly work done report vs month

     3. Yearly progress report
        
        * Yearly progress report details - Consolidate every month work done data from Monthly progress reports month wise and form yearly work done 
          report
        * Yearly progress report graph - Form a graph yearly work done report vs year


   **2. Financial**

        The financial status of the project involves the capital amount involved in project, funds received from client, project stage payment status.  

      1. Billing details - 

         For every project funds rotation is very important for healthy progress of project. To maintain that project contract provide stage payments 
         option. It is important to maintain that record and analyze to know the Profit/Loss status of the project.  

        * Get Inputs from user in predefined template for the Running Account bills.
        * Billed Abstract - Consolidate all running account bills in single abstract.

      2. Turn over details of the project along with the graph

        * Financial turn over(Gross billed amount) details from (previous year March to present year march) along with the graph (turn over amount vs 
          year)

      3. Billing vs work done comparison along with the chart 

       * Comparison chart physical workdone amount vs billed amount along with the graph

