## E-Mail Recipience API: Creating tickets and answers

Messages can be fed into the system via a REST interface of the ticket system, which can be addressed by an external service via an HTTPS request. The external service, in this case our command-line tool, cannot receive genuine emails, but it can create emails and send them as JSON formatted to the ticket creation API (see [`api_in.ReceiveMail`](https://github.com/mortenterhart/trivial-tickets/blob/master/api/api_in/api_in.go#L81)). 

The API expects the parameters `from` (the sender's email address), `subject` (the subject of the ticket) and `message` (the actual message). These are meticulously searched for inconsistencies (e.g. missing or too many parameters) and trigger an error if necessary. Each erroneous query results in a return status (response code) of `400 Bad Request`. In addition, the system checks whether the sender e-mail address is valid.

If the request was made correctly, a new ticket with the respective parameters is created and an OK status is returned to the caller as JSON. To confirm the creation, a noreply e-mail is created for the sender so that he can be sure that his ticket has been created. In this mail he will also find a link to the ticket, because only logged in users can see a list of tickets. There is also a mailto link in the mail that can be used to create an email that can create a new response to the created ticket. For this, the subject of the email must have a certain syntax:

```text
[Ticket "<Ticket id>"] <Ticket subject>
```

If this syntax is given in the subject and the ticket id exists, the message is appended to this ticket. If the ticket had the status "Closed", it is reset to "Open". Also in this case a notification email will be sent to the sender. A further advantage of this method is that an email ping pong can be prevented, since automatic reply messages (e.g. from absence assistants) are sent to the noreply email address and thus no reply is sent.

### Request Information and Headers

The API is accessible under the following URL with the specified HTTP method and content type.

| **Property** | **Value**.         |
| :----------: | :----------------: |
| HTTP Method  | `POST`             |
| URL          | `/api/receive`     |
| Content-Type | `application/json` |

**Resulting URL**: `https://localhost:<PORT>/api/receive`

### Sample HTTP request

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
```

### Request Parameters

The parameters have to be formatted as JSON (see the [Example Request](#example-request) below). The request is examined in terms of checking for all required parameters, checking that there are no additional parameters than the defined ones, checking the parameter data types and checking the validity of the supplied email address. If any of these checks is unsuccessful the request is considered to be invalid and is aborted with a `400 Bad Request` response status.

| **Parameter** | **Type**  | **Required** |**Description** |
| :-----------: | :-------: | :----------: | :------------- |
| `from`        | string    | required     | The sender's email address (usually the customer's email address). The email address is checked to be valid. |
| `subject`     | string    | required    | The subject attached to the new ticket. If the subject has the certain syntax described above and if the applied ticket id exists a new answer is created to this ticket rather than a new ticket. |
| `message`     | string    | required    | The message for the ticket or answer. |

### Response Parameters

If the request was successful or if the used method is not permitted by the API the response is in the JSON format. The `Content-Type` header is set to `application/json` accordingly. If the request is invalid or if an internal server error occurred (e.g. the server could not create the ticket file) the response is given as plain text with the response status and an error message.

A JSON response consists of the following parameters:

| **Parameter** | **Type** | **Description** |
| :-----------: | :------: | :-------------- |
| `status`      | integer  | The HTTP response status code. |
| `message`     | string   | A message describing the response status. |

### Response Statuses

The following HTTP statuses can be returned by the API.

| **Status** | **Reason** |
| :----- | :----- |
| `200 OK` | The request was processed successfully. A new ticket or answer has been created alongside with an email informing about the change. |
| `400 Bad Request` | The request was invalid. Possible reasons: invalid JSON syntax, missing required properties, additional properties, mismatching property data types or invalid email address. |
| `405 Method Not Allowed` | The used method other than `POST` is not permitted. Use `POST` instead. |
| `500 Internal Server Error` | There was a problem while reading the request body or while writing the ticket file. |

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

## E-Mail Dispatch API: Fetching Mails

The E-Mail Dispatch API is primarily used to retrieve the emails generated by the server. The request is a simple `GET` request without any parameters. Note that the request body is not validated against emptiness, but is ignored completely. 

### Request Information and Headers

| **Property** | **Value** |
| :------: | :---: |
| URL      | `/api/fetchMails` |
| Method   | `GET` | |

Resource URL: `https://localhost:<PORT>/api/fetchMails`

### Request Parameters

No parameters accepted.

### Response Parameters

```json
{
    "GdDEFr5Bg3": {
        "from": "no-reply@trivial-tickets.com",
        "id": "GdDEFr5Bg3",
        "message": "Sehr geehrter Kunde, sehr geehrte Kundin,\n\nIhr Ticket 'jEOxHA5dVP' ist erfolgreich erstellt worden.\nWenn Sie eine neuen Kommentar zu diesem Ticket schreiben wollen,\nnutzen Sie bitte den folgenden Link: mailto:support@trivial-tickets.com?subject=%5BTicket%20%22jEOxHA5dVP%22%5D%20Example%20API%20request\n-----------------------------\nKunde:      customer@example.com\nSchlüssel:  jEOxHA5dVP\nURL:        https://localhost:8443/ticket?id=jEOxHA5dVP\nBearbeiter: kein Bearbeiter zugewiesen\nStatus:     Offen\n\nBetreff: Example API request\n\nShowing an example call to the E-Mail Recipience API\n\n-----------------------------\n\nMit freundlichen Grüßen\nIhr trivial-tickets Team\n\nDiese Meldung wurde automatisch durch trivial-tickets.com generiert.\nBitte antworten Sie nicht auf diese E-Mail.",
        "subject": "[trivial-tickets] Example API request",
        "to": "customer@example.com"
    },
    "Vs8KaELgC7": {
        "from": "no-reply@trivial-tickets.com",
        "id": "Vs8KaELgC7",
        "message": "Sehr geehrter Kunde, sehr geehrte Kundin,\n\nIhr Ticket 'plvGRdlTgj' ist erfolgreich erstellt worden.\nWenn Sie eine neuen Kommentar zu diesem Ticket schreiben wollen,\nnutzen Sie bitte den folgenden Link: mailto:support@trivial-tickets.com?subject=%5BTicket%20%22plvGRdlTgj%22%5D%20Example%20API%20request\n-----------------------------\nKunde:      customer@example.com\nSchlüssel:  plvGRdlTgj\nURL:        https://localhost:8443/ticket?id=plvGRdlTgj\nBearbeiter: kein Bearbeiter zugewiesen\nStatus:     Offen\n\nBetreff: Example API request\n\nShowing an example call to the E-Mail Recipience API\n\n-----------------------------\n\nMit freundlichen Grüßen\nIhr trivial-tickets Team\n\nDiese Meldung wurde automatisch durch trivial-tickets.com generiert.\nBitte antworten Sie nicht auf diese E-Mail.",
        "subject": "[trivial-tickets] Example API request",
        "to": "customer@example.com"
    }
}
```

### Response Statuses

The following HTTP statuses can be returned by the API.

| **Status** | **Reason** |
| :----- | :----- |
| `200 OK` | The request could be processed succesfully. The remaining emails to be sent are returned as JSON. |
| `405 Method Not Allowed` | The used method other than `GET` is not permitted. Use `GET` instead. |
| `500 Internal Server Error` | An unexpected error occurred while building the JSON response. |

## E-Mail Dispatch API: Verifying sent Mails