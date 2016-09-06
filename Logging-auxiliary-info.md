The "outcome" of an experimental unit can include info other than the reward. This auxiliary information can be logged using [[ReportOutcome|https://github.com/Microsoft/mwt-ds/blob/master/client/ClientDecisionService/DecisionServiceClient.cs#L327]]. The argument can be any valid JSON string. For example,

    ReportOutcome("{\"myReward\" = 1, \"otherInformation\" = \"tablet user\"}", "<eventId>")

`ReportOutcome` can be called multiple times for the same experimental unit, but only the last call will be used by the Join Service.

**Important**. Do not use `ReportReward` in conjunction with `ReportOutcome`. Instead, report the reward via `ReportOutcome`. (The reward can be reported under an arbitrary name, but we'll use `myReward` for concreteness.) Then make a simple modification to the Join Service as described below. Recall that the Join Service is implemented as an Azure Stream Analytics (ASA) query that is provided in your deployment of the Decision Service. This query should be modified as follows: look for `-observation.v` and replace it with `-observation.v.myReward`. 