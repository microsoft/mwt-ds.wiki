# Provisioning
Apart from forking the repository, you'll have to update [[azuredeploy.json|https://github.com/Microsoft/mwt-ds/blob/master/provisioning/azuredeploy.json]] and update the "assetLocation" variable to point to your fork.

# Online Trainer
The online trainer code can be found [[here|https://github.com/eisber/vowpal_wabbit/tree/master/cs/azure]]. For your deployment to make use of it update [[DeploymentController.cs|https://github.com/Microsoft/mwt-ds/blob/master/mc/Controllers/DeploymentController.cs#L50]] (cspkgLink).

For local development use  [[DownloadServiceConfiguration.ps1|https://github.com/eisber/vowpal_wabbit/blob/master/cs/azure_service/DownloadServiceConfiguration.ps1]] to get a replica of settings from a deployed online trainer.

# Management Center
For local development use [[DownloadAppSettings.ps1|https://github.com/Microsoft/mwt-ds/blob/master/mc/DownloadAppSettings.ps1]] to get a replica of settings from a deployed management center.

# Unit Tests
Unit tests are prioritized using [[[Priority]|https://msdn.microsoft.com/en-us/library/microsoft.visualstudio.testtools.unittesting.priorityattribute.aspx]] attribute. 

* Priority(0): run as part of continuous integration. Fast test, not requiring mockup HTTP server.
* Priority(1): run as part of continuous integration. Slow test, requiring mockup HTTP server.
* Priority(2): run as part of nightly build. Very slow test, performing provisioning.