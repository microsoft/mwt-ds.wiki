It is possible to delay reward computation to a later stage in the Decision Service. The outcome of an experimental unit can consist of multiple "fragments", and the reward can be computed from these fragments by the Join Service. 

Outcomes can be logged using [[ReportOutcome|https://github.com/Microsoft/mwt-ds/blob/master/client/ClientDecisionService/DecisionServiceClient.cs#L327]]. The only constraint for the string is to be valid JSON. For example,

    ReportOutcome("{\"myReward\" = 1, \"otherInformation\" = \"tablet user\"}", "<eventId>") 

[[ReportOutcome|https://github.com/Microsoft/mwt-ds/blob/master/client/ClientDecisionService/DecisionServiceClient.cs#L327]] can be called multiple times for the same experimental unit, but only the last call will be used by the Join Service. 

To compute the reward in the Join Service, modify the Azure Stream Analytics join query in your Decision Service deployment. Look for _-observation.v_ and following the above example you can change it to _-observation.v.myReward_. Whatever outcome you log, you'll have to be able to convert to a single float at this point.
As Azure Stream Analytics SQL is declarative not all reward functions will be expressable, you can integrate with AzureML (see [[AzureML/ASA Integration|https://azure.microsoft.com/en-us/documentation/articles/stream-analytics-how-to-configure-azure-machine-learning-endpoints-in-stream-analytics/]]).

 