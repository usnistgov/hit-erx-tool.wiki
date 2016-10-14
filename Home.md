Welcome to the Erx Tool wiki!

# Transport Configuration
## Authorization
To send a message to the ERX tool, you need to have an account and to be logged in at the time you send a message. In your HTTP request, there must be an authorization header for which the value is “Basic (Base64Encoded)[username:password]”. To find the username and password, you can open the Transport Settings page. **The password needs to be under its encrypted form**. 

For exemple if the username is Seube and the password is bdbd550aa069e504cad25235b4d38abd7a4c4e0c1da1efcaf3e56f566cbe52f9, you’d have to encode in base64 the string “Seube:bdbd550aa069e504cad25235b4d38abd7a4c4e0c1da1efcaf3e56f566cbe52f9” (using https://www.base64encode.org/ for example). The result of the encoding is “U2V1YmU6YmRiZDU1MGFhMDY5ZTUwNGNhZDI1MjM1YjRkMzhhYmQ3YTRjNGUwYzFkYTFlZmNhZjNlNTZmNTY2Y2JlNTJmOQ==”, so your header would be: 
 
> Authorization: Basic U2V1YmU6YmRiZDU1MGFhMDY5ZTUwNGNhZDI1MjM1YjRkMzhhYmQ3YTRjNGUwYzFkYTFlZmNhZjNlNTZmNTY2Y2JlNTJmOQ==
 
_More info here: https://www.httpwatch.com/httpgallery/authentication/ (section 10.1 - Basic Authentication)._  

## Content type and Accept
In addition to the Authorization header, you also need to set the Content-Type and Accept headers. The value of those headers depends on which protocol you're using:

### REST and Surescript

REST and Surescript endpoints consumes text/xml content, so you need to set:

> Content-Type: text/xml

### UrlEncoded

The UrlEncoded endpoint consumes application/x-www-form-urlencoded, so you need to set:

> Content-type: application/x-www-form-urlencoded

## Message content
Here is an exemple of a Newrx message as we're expecting to receive on the endpoint:
### REST EDI
### REST XML
### Surescript

`<?xml version="1.0" encoding="utf-8"?>`
`<Message xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" version="010" release="006" xmlns="http://www.ncpdp.org/schema/SCRIPT">`
    `<Header>`
        `<To Qualifier="P">1619967999</To>`
        `<From Qualifier="D">3030000003</From>`
        `<MessageID>78070437</MessageID>`
        `<SentTime>20161013'T'122918</SentTime>`
    `</Header>`
    `<Body>`
        `<EDIFACTMessage>VU5BOisuLyonVUlCK1VOT0E6MCsrNzgwNzA0Mzc6QysrKzE2MTk5Njc5OTk6RCszMDMwMDAwMDAzOlArMjAxNjEwMTM6MTIyOTE4J1VJSCtTQ1JJUFQ6MDEwOjAwNjpORVdSWCszNjU1NytSWDEyMydQVkQrUEMrMTYxOTk2Nzk5OTpIUEkqQk02MDQwNjA2OkRIKysrTWFjQ2xhcmU6U3VzYW4rK0NsaW5pYyBPbmU2KzEwMTA1IFRyYWlsYmxhemVyIEN0OlBvcnRsYW5kOk9SOjk3MjE1KzUwMzQ3MzIyMzM6VEUnUFZEK1AyKzE2Mjk5MDA6RDMqMzAzMDAwMDAwMzpIUEkrKysrK01haWwgT3JkZXIgUGhhcm1hY3kgMTAuNk1VIE5PQ1MrMTYyOS05MCBTdXBwbHkgTG46U2FpbnQgTG91aXM6TU86NjMxMDUrMzE0MjYwMzE0MjpURSdQVFQrMSsxOTU3MDMyMStCaXNjYXluZTpTb3BoaWErRitQQVRJRU5USUQ6RUorOTkxIE1vbnJvZSBBdmVudWU6UG9ydCBDaGFybG90dGU6Rkw6MzM5NTIrOTQxMjAxMTIyMzpURSdEUlUrUDpQcm9jYXJkaWEgWEwgMzAgTUcgT3JhbCBUYWJsZXQ6MDAwNjkyNjUwNDE6TkQ6OjMwOjoyMDc3NzI6U0JEOjI0IEhSIE5pZmVkaXBpbmUgMzAgTUcgRXh0ZW5kZWQgUmVsOmVhc2UgT3JhbCBUYWJsZXQgW1Byb2NhcmRpYV06OkFBOkM0MjkyNzpBQjpDMjgyNTMrOjUzOjM4OkFDOkM0ODU0Mis6VGFrZSAxIHRhYmxldCBhIGRheSBieSBtb3V0aCBmb3Igc2V2ZW4gZGF5cywgdGhlbiB0YWtlIDIgdGFibGV0cyBieSBtbzp1dGggb25jZSBhIGRheS4rODU6MjAxNTExMjA6MTAyKlpEUzozMDo4MDQrMStSOjArMTpJMjAxOkFCRidTSUcrMTpUSEVOKzIwMTMwNzMxOjE0LjAxZCsyOlRha2UgMSB0YWJsZXQgYSBkYXkgYnkgbW91dGggZm9yIHNldmVuIGRheXMsIHRoZW4gdGFrZSAyIHRhYmxldHMgYnkgbW91dGggb25jZSBhIGRheS4rMTp0YWtlOjE6NDE5NjUyMDAxOjo6OjE6dGFibGV0OjI6QzQyOTk4KysrYnkgbW91dGg6MToyNjY0MzAwNisrOjo6Ojo6Ojo6OjoxOmRheToxOjI1ODcwMzAwMSs3OmRheToxOjI1ODcwMzAwMSdTSUcrMisyMDEzMDczMToxNC4wMWQrMjpUYWtlIDEgdGFibGV0IGEgZGF5IGJ5IG1vdXRoIGZvciBzZXZlbiBkYXlzLCB0aGVuIHRha2UgMiB0YWJsZXRzIGJ5IG1vdXRoIG9uY2UgYSBkYXkuKzE6dGFrZToxOjQxOTY1MjAwMTo6OjoyOnRhYmxldDoyOkM0Mjk5OCsrK2J5IG1vdXRoOjE6MjY2NDMwMDYrKzo6Ojo6Ojo6Ojo6MTpkYXk6MToyNTg3MDMwMDEnVUlUKzM2NTU3KzgnVUlaKysxJw==`
        `</EDIFACTMessage>`
    `</Body>`
`</Message>`

Where the content of the EDIFACTMessage tag is the EDI message encoded in base 64.

### UrlEncoded