## Create a new Ticket

If you are not logged in, fill in the fields on the start page and click on <kbd>Create ticket</kbd>. In the following ticket view you can add comments to the ticket. Since normal users do not log in, a user cannot automatically display all his or her tickets when he or she accesses the page again. However, it is possible to find the created ticket using the Ticket ID `<ticket-id>` by entering the URL

```text
https://localhost:<Port>/ticket?id=<ticket-id>
```

in the address bar of the browser. In addition, the users receive an email with a link to their ticket via the mailing service connected to the Mail API (see :book: [Mail API Reference](Mail-API-Reference) for more information). Registered users can create tickets by selecting <kbd>Create ticket</kbd> in the navigation.

## Assign a user to a Ticket

This action can only be performed by registered users in the web interface. For this purpose, a user can be selected from a selection field for each unassigned ticket under the navigation point <kbd>All tickets</kbd>. A click on <kbd>Assign</kbd> confirms the selection of the agent. Editors who have just activated the vacation mode cannot be selected.

## View Tickets

Logged-in users get the tickets assigned to them displayed on the dashboard. For each ticket there is also a button which can be used to open it. Tickets can only be opened by the editor assigned to them. Tickets that do not yet have an editor can be opened by any registered user (via the navigation point <kbd>All Tickets</kbd>).

Another method to open a ticket is to type the URL pointing to the specific ticket into the browser's address bar. To do this, you need to know the exact ticket id to be inserted as a URL query parameter. This is described in :paperclip: [Create a new Ticket](#create-a-new-ticket) above.

## Changing the Status of a Ticket

There are three different processing statuses for a ticket:

* **Open** (The ticket is not assigned yet)
* **In Progress** (The ticket is assigned and being processed)
* **Closed** (The ticket has been processed and is closed)

A user can change the status of the tickets assigned to him at any time by opening the ticket and selecting the status from a selection list and then confirming his changes with a click on <kbd>Save</kbd>. In addition, the status is automatically changed for certain events. If an editor is assigned to a ticket, its status automatically changes to _In Progress_. If an editor chooses <kbd>Release ticket</kbd> on his dashboard for one of his tickets, the status automatically changes to _Open_. If two tickets are merged, the ticket merged to the other one is closed. And finally, if a new answer is created using the E-Mail Recipience API and the corresponding ticket is already closed it is opened again.

## 