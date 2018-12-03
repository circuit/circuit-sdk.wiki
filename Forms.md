The forms feature allows sending interactive forms as part of a regular text message. When a user submits the form, the `formSubmission` event is raised containing the form data.

<kbd><img src="https://raw.githubusercontent.com/circuit/circuit-sdk/master/docs/wiki-images/forms1.png" width="320px"></kbd>

## JS SDK 

### Posting a form
Posting a form is done by including the `form` attribute as part of content of the `addTextItem` and `updateTextItem` APIs.

```javascript
  client.addTextItem(convId, {
    content: 'Fill out the form to register a complaint',
    form: {
    "id": "myform1234",
    "title": "Complaint Form",
    "controls": [{
      "type": "INPUT",
      "name": "issue",
	  "text": "Describe the problem",
      "rows": 3
    }, {
      "type": "BUTTON",
      "text": "Send",
      "action": "submit"   
    }]  
  }) 
```

## REST API ([swagger](https://circuitsandbox.net/rest/v2/swagger/ui/index.html))
The REST API also supports sending forms and register webhooks for form submissions. 

An example using the REST API to post forms and handle their submissions is the [Trivia Game](https://github.com/circuit/trivia) example. See code for [form posting](https://github.com/circuit/trivia/blob/master/functions/webhook/index.js#L65) and [webhook registration](https://github.com/circuit/trivia/blob/master/functions/manage/index.js#L80) and [webook handling](https://github.com/circuit/trivia/blob/master/functions/webhook/index.js#L324)
