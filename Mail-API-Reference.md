## E-Mail Recipience API

Messages can be fed into the system via a REST interface of the ticket system, which can be addressed by an external service via an HTTPS request. The external service, in this case our command-line tool, cannot receive genuine emails, but it can create emails and send them as JSON formatted to the ticket creation API (see [`api_in.ReceiveMail`](https://github.com/mortenterhart/trivial-tickets/blob/master/api/api_in/api_in.go#L81)). The API expects the parameters `from` (the sender), `subject` (the subject of the ticket) and `message` (the actual message). These are meticulously searched for inconsistencies (e.g. missing or too many parameters) and trigger an error if necessary. Each erroneous query results in a return status (response code) of `400 Bad Request`. In addition, the system checks whether the sender e-mail address is valid.

If the request was made correctly, a new ticket with the respective parameters is created and an OK status is returned to the caller as JSON. To confirm the creation, a noreply e-mail is created for the sender so that he can be sure that his ticket has been created. In this mail he will also find a link to the ticket, because only logged in users can see a list of tickets. There is also a mailto link in the mail that can be used to create an email that can create a new response to the created ticket. For this, the subject of the email must have a certain syntax:

```text
[Ticket "<Ticket id>"] <Ticket subject>
```

If this syntax is given in the subject and the ticket id exists, the message is appended to this ticket. If the ticket had the status "Closed", it is reset to "Open". Also in this case a notification email will be sent to the sender. A further advantage of this method is that an email ping pong can be prevented, since automatic reply messages (e.g. from absence assistants) are sent to the noreply email address and thus no reply is sent.

### Resource Information and Headers

| Property | Value |
| :------: | :---: |
| URL      | `/api/receive` |
| Method   | `POST` | |
| Content-Type | `application/json` |

Resource URL: `https://localhost:<PORT>/api/receive`

### Required Parameters

The parameters have to be formatted as JSON.

| Parameter | Type  | Description  |
| :-------: | :---: | :---------- |
| `from`    | string | The sender's email address (usually the customer's email address). The email address is checked to be valid. |
| `subject` | string | 

### Response Statuses

| Status | Reason |
| :----- | :----- |
| `200 OK` | |
| `400 Bad Request` | |
| `405 Method Not Allowed` | |
| `500 Internal Server Error` | |

### Example Request

```bash
curl -v --insecure -X POST https://localhost:8443/api/receive -d '{
    "from": "customer@example.com",
    "subject": "Example API request",
    "message": "Showing an example call to the E-Mail Recipience API"
}'
```

```http
POST /api/receive HTTP/1.1
Accept: application/json, */*
Accept-Encoding: gzip, deflate
Connection: keep-alive
Content-Length: 133
Content-Type: application/json
Host: localhost:8443

{
    "from": "customer@example.com",
    "subject": "Example API request",
    "message": "Showing an example call to the E-Mail Recipience API"
}

HTTP/1.1 200 OK
Content-Length: 43
Content-Type: application/json
Date: Wed, 23 Feb 2019 10:27:25 GMT

{
    "message": "OK",
    "status": 200
}
```

