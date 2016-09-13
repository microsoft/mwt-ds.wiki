The "outcome" of an experimental unit can include info other than the reward. This auxiliary information can be logged using [[ReportOutcome|https://github.com/Microsoft/mwt-ds/blob/master/client/ClientDecisionService/DecisionServiceClient.cs#L327]]. The argument can be any valid JSON string. For example,

    ReportOutcome("{\"myReward\" = 1, \"otherInformation\" = \"tablet user\"}", "<eventId>")

Likewise, [web API](https://github.com/Microsoft/mwt-ds/wiki/HTTP-API-Reference) can be used: use same API as for reporting a reward, but include the JSON string in the body.

**Important**. Currently the auxiliary information can be used for delayed reward computation, but is not stored afterwards. `ReportOutcome` and `ReportReward` can be called multiple times for the same experimental unit, but only the last call will be used by the Join Service. These limitations can be side-stepped via a custom implementation of the Join Service. (Recall that the Join Service is implemented as an Azure Stream Analytics (ASA) query provided in your deployment of the Decision Service.) The implementation difficulty depending on a particular scenario, and we may be able to help. Please contact us with more details if interested. 
