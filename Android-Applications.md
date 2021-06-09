## User App

The app is for you who would like to report your emergency situations. The backend used for this app is Firebase where we implemented the authentication service, Firebase Storage and Realtime Database to record the reports of the users.


#### SOS Panic Button

This feature is designed to report an emergency situation through voice recording. We also provided .. for people who are unable to speak at the moment. Then, we used the Google Cloud speech-to-text API to get transcriptions from the report. After that, the REST API will catch the text transcription and begin to classify the type of report and entities.

#### News Feed

We provide this feature to give you interesting news that you would like to read by using News API.

#### Tips Section

Got in an emergency situation and don't know what to do? We covered it up in this feature! We got several tips that you can look at, contains text and videos that will redirected to YouTube.

***

## Responder App

#### Reports Feed

#### Update Report Status

Status types:
* `Waiting for responder`: Accepting user report, responder reading the automated reports
* `Responder on progress`: Responder on his/her way to the reporter's location
* `Case resolved`: When the emergency case is resolved