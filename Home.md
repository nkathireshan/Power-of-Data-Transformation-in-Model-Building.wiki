# The Power of Data Transformation in Model Building !

 As most of us know that, for any Data Science Project, out of the total time spent for the project, most part will be spent on pre model building stage or pre-processing stage; which includes, Data extraction, Data Cleaning, Data Formating, New Features Extraction, Data Transformation such as Normalization, distance matrix, frequency or response rate, converting Categorical variable to number, Binning , Dummy-Fying , Clustering etc..,

In this Post we are going to focus mainly about the Data transformation using Response rate calculation and its help in model improvisation.

### Well ! What is Response Rate ?

In survey research, Response rate, also known as Completion rate or Return rate, is the number of people who answered the survey divided by the number of people in the sample. It is usually expressed in the form of a percentage (Value between 0 to 1).


***
##### Confusing? Don't worry, we will learn this with an example:
I have created a sample data for explanation


    Col1 	Col2	Response
    a	w	1
    b	x	1
    b	z	0
    a	w	0
    a	w	1
    b	z	0

we are going to calculate the Response rate against each group/level of data, i.e first we are going to identify the groups by combining the predictors(Individual Variables) to have groups in the data set, and then calculate either the True or False Response against the total responses in the particular group.


    Grouping the above data as:
    Combination	    Response
    aw	     	      1
    bx	     	      1
    bz	     	      0
    aw	     	      0
    aw	     	      1
    bz	     	      0

Response Rate Calculation:
Lets consider the Response Value 1 as True and 0 as False for understanding:

    Groups	1(True)	0(False)  Total Response  True Response Rate	False Response Rate
    aw	  2	  1	    3		    0.666666667		    0.333333333
    bx	  1	  0	    1		    1		    	    0
    bz	  0	  2	    2		    0		    	    1

Once arriving at the response rate, we can directly use the newly created response rate columns for model building, and it does the Magic!