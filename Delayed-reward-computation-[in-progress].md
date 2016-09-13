The reward does not need to be logged explicitly by the Client Library. Instead, it can be computed later by the Decision Service.

## Default reward

When no information is logged about the reward or "outcome" of a given experimental unit, a
configurable “default reward” is substituted by the Join Service. For example, the absence of a click does not typically get logged explicitly as a specific "no-click" outcome with a specific reward, and the "default reward" is used instead.
 
The default value for the "default reward" is 0. To change it, open the ASA join query in your Decision Service deployment, look for the line 

    WHEN observation IS NULL THEN 0 -- default cost

and change 0 to some other number. 

## Complex outcomes

The "outcome" of an experimental unit can consist of one or more "fragments", and the reward can be defined as a function of these fragments. The exact reward definition may be not fully known in advance, or may change in the future. Then it is possible to log all pertinent outcome fragments (see [this Wiki page](https://github.com/Microsoft/mwt-ds/wiki/Logging-auxiliary-info/) for the details), and compute the reward later in the Join Service.

To compute the reward, open the ASA join query in your Decision Service deployment, look for the line 
   
    ELSE -observation.v -- insert custom reward function using ASA SQL, JavaScript or AzureML

and change `-observation.v` to a valid expression in the ASA query language. 

For a concrete example, suppose the logged outcome includes numerical properties A and B, and the reward is is defined as A+B. Then `-observation.v` should be changed to `observation.v.A + observation.v.B`.


