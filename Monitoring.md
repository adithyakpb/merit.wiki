## How is monitoring different from evaluation?
 - there are some similarities. the metrics that are calculated during evaluation using testsets, can be estimated if there is a definition for MODE-Monitoring

all the info that is required for monitoring is in the `interaction`(BaseInteraction) defined. an interaction is a list of events(BaseInteractionComponent)(requests, responses, etc.)

we can have multiple clients logging multiple events. 
we need to define the
1. list of clients
2. list of events per client, with each event having a payload with fields containing information
3. Metrics and the fields-parameter mapping
UI: client-nodes -> event-type nodes -> metrics



Metrics for Monitoring.
   - cost ?how
   - number of tokens
