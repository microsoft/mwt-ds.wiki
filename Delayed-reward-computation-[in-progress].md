The reward does not need to be logged explicitly by the Client Library. Instead, the "outcome" of an experimental unit can be logged as one or more "fragments" of arbitrary type, and the reward can be computed from these fragments later by the Decision Service.

Delayed reward computation may be necessary if the outcome fragment(s) do not always specify the numerical reward as an explicit field. For example, the absence of a click does not typically get logged explicitly as a specific "no-click" outcome with a specific reward. Instead, the default reward value for the "no-click" outcome must be inserted in post-processing.

Outcomes can be logged using [[ReportOutcome|https://github.com/Microsoft/mwt-ds/blob/master/client/ClientDecisionService/DecisionServiceClient.cs#L327]]. The only constraint for the string is to be valid JSON. For example,

    ReportOutcome("{\"myReward\" = 1, \"otherInformation\" = \"tablet user\"}", "<eventId>") 

[[ReportOutcome|https://github.com/Microsoft/mwt-ds/blob/master/client/ClientDecisionService/DecisionServiceClient.cs#L327]] can be called multiple times for the same experimental unit, but only the last call will be used by the Join Service. 

The reward should be computed from the outcome fragment(s) by the Join Service. Recall that the Join Service is implemented as an Azure Stream Analytics (ASA) query. To compute the reward, modify the provided ASA query in your Decision Service deployment. Look for _-observation.v_ and following the above example you can change it to _-observation.v.myReward_. Whatever outcome you log, you'll have to be able to convert to a single float at this point.
As Azure Stream Analytics SQL is declarative not all reward functions will be expressable, you can integrate with AzureML (see [[AzureML/ASA Integration|https://azure.microsoft.com/en-us/documentation/articles/stream-analytics-how-to-configure-azure-machine-learning-endpoints-in-stream-analytics/]]).

 