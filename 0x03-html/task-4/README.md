# Task 4: Web Forms & Native Validation

## Validation Test Table

| Field | Input Used | Expected Result | Actual Result |
| :--- | :--- | :--- | :--- |
| Full Name (required) | *(Left empty)* | Browser stops submission and asks to fill out the field. | Stopped submission with "Please fill out this field." |
| Full Name (minlength="3") | Ab | Browser stops submission because name is under 3 letters. | Stopped submission with "Please lengthen this text to 3 characters or more." |
| Email (type="email") | guest.sigimo.et | Browser stops submission because @ is missing. | Stopped submission with "Please include an '@' in the email address." |
| Username (pattern) | muaz_1 | Browser stops submission because _ is not allowed and shows the title message. | Stopped submission showing custom title hint. |
| Password (minlength="8") | 1234 | Browser stops submission because password is under 8 characters. | Stopped submission with "Please lengthen this text to 8 characters or more." |
| Visit Date (min/max) | 2025-01-10 | Browser stops submission because date is before 2026-12-01. | Stopped submission with "Value must be 12/01/2026 or later." |
| Number of Visitors (min/max) | 20 | Browser stops submission because number is greater than 15. | Stopped submission with "Value must be less than or equal to 15." |
| Terms Checkbox (required) | *(Unchecked)* | Browser stops submission until the required rules box is checked. | Stopped submission with "Please check this box if you want to proceed." |

## Short Answers

1. Difference between GET and POST (with the query string observed):
   GET puts form values into the page URL so searches can be bookmarked or shared. When I typed bilille into the search form and submitted it, the browser address bar showed /search?q=bilille. POST sends form data hidden inside the HTTP request body instead of the URL, which is safer for passwords and personal registration details.

2. **Difference between submit, reset, and button types:**
   - type="submit" checks form validation and sends the form data to the server URL in action.
   - type="reset" erases everything typed into the form and returns all fields to their starting defaults.
   - type="button" does nothing by itself unless custom JavaScript is attached to it.

3. Why browser validation alone is not enough to protect a real server:
   Anyone can turn off or edit HTML attributes like required or minlength using browser DevTools, or send raw data straight to a server without using a browser. A real server must always check and clean every input on the backend too.
