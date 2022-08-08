*calcHz*
* Given a list containing two numbers (time in ms) at which two concurrent samples were takes, this function will calculate the sampling frequency.
* Used to accurately calculate a list of time (in seconds, as opposed to sample #) at which each FSR reading was taken.

*readRespData*
* Given a file of the form:
> (time elapsed in ms); (FSR reading)

read the second value (FSR reading) into a list of 'vals'
* Calculate the corresponding time elapsed (in seconds) for each FSR sample, returning a time_list of the same dimension as the vals list.

*runningMean*
* Given the readings from the FSR, calculate a running average of the data to smooth out noise from the signal

*calcDifferential*
* Given the list of FSR values and the corresponding time list, calculate the first order discrete differential of the vals data. 
* Return the list of differential data, as well as adjusted time values for the data such that the time (in seconds) aligns with the original time list.

*findRespiratoryPhase*
* Given the list of differential values from *calcDifferential*, create a dictionary with two keys, 'insp' & 'exp'. Each contains a list of  lists as their values. Each list inside the list contains the start and end of inspiration/expiration respectively in time. Example below:
> {'insp': [ [start_time, end_time], [1.1, 1.5] ], 'exp': [ [start_time, end_time], [1.6, 2.1] ]}

*indexOfClosest*
* Returns the index of a number closest to the passed in num.
* Used when graphing the data, if the user wants the x_min to be 1 but the time_list does not contain 1, the program will use the closest number to 1 in the time_list

*graphResp*
* Graphs all calculated data via pyplot, labeling and organizing data accordingly.

***doRespAnalysis***
* Given only the name of a .txt file in the local directory, analyze, smooth, categorize all data. 
* Graphs data but does not invoke plt.show() so that if someone wants to use the functions in this file in another python script, the plot will not automatically show
* Returns vals (original FSR readings), time_list (list matching vals containing the time [in s] elapsed for each sensor reading), diff (first order differential of vals after smoothing), diff_time_vals (list matching diff containing the time [in s] elapsed for each calculated datapoint)
