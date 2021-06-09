## User App

The user app is for users who would like to report their emergency situations. In the user app, there are several key features such as the SOS module itself where we used the Google Cloud speech to text API to get transcriptions from the report, and a news feed module where we used the API from News API. The responder app is served for the responders to receive the automated reports from the users, the responder app can update the status of the emergency whether it is either: Waiting for responders, on progress, or resolved. The backend used for this app is Firebase where we implemented the authentication service, Firebase Storage and Realtime Database to record the reports of the users.


#### SOS Panic Button

This feature is designed for you to report you emergency situation through voice recording. We also provided .. for people who are unable to speak at the moment. Then, we used the Google Cloud speech-to-text API to get transcriptions from the report. After that, the REST API will catch the text transcription and begin to classify the type of report and entities.

#### News Feed

We provide this feature to give you interesting news that you would like to read by using News API.

#### Tips Section

Got in an emergency situation and don't know what to do? We covered it up in this feature! We got several tips that you can look at, contains text and videos that will redirected to YouTube.

## Responder App
1. Reports Feed
2. Update Report Status

Status types:
* `Waiting for responder`: Accepting user report, responder reading the automated reports
* `Responder on progress`: Responder on his/her way to the reporter's location
* `Case resolved`: When the emergency case is resolved