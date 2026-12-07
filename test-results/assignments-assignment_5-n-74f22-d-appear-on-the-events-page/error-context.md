# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: assignments\assignment_5.spec.js >> newly created event should appear on the events page
- Location: tests\assignments\assignment_5.spec.js:3:1

# Error details

```
TypeError: Cannot read properties of undefined (reading 'title')
```

```
TypeError: Cannot read properties of undefined (reading 'id')
```

# Page snapshot

```yaml
- generic [active] [ref=f1e1]:
  - status "Loading" [ref=f1e3]
  - alert [ref=f1e4]
```

# Test source

```ts
  1  | const base = require('@playwright/test');
  2  | const { expect } = base;
  3  | 
  4  | const LOGIN_URL = 'https://eventhub.rahulshettyacademy.com/login';
  5  | const API_BASE_URL = 'https://api.eventhub.rahulshettyacademy.com';
  6  | 
  7  | const credentials = {
  8  |   email: 'jebudaitya@gmail.com',
  9  |   password: 'Jebu&357@uto',
  10 | };
  11 | 
  12 | exports.test = base.test.extend({
  13 | 
  14 |   // Task 1: UI login fixture — returns an already-authenticated page
  15 |   authenticatedPage: async ({ browser }, use) => {
  16 |     const context = await browser.newContext();
  17 |     const page = await context.newPage();
  18 | 
  19 |     await page.goto(LOGIN_URL);
  20 |     await page.locator('#email').fill(credentials.email);
  21 |     await page.locator('#password').fill(credentials.password);
  22 |     await page.getByRole('button', { name: 'Sign In' }).click();
  23 |     await expect(page.getByText('Featured Events')).toBeVisible();
  24 | 
  25 |     await use(page);
  26 |     await context.close();
  27 |   },
  28 | 
  29 |   // Task 2: API event-creation fixture — returns the created event's data
  30 |   createEvent: async ({ playwright }, use) => {
  31 |     const apiContext = await playwright.request.newContext({ baseURL: API_BASE_URL });
  32 | 
  33 |     // confirmed response shape: { success, token, user: { id, email } }
  34 |     const loginRes = await apiContext.post('/api/auth/login', { data: credentials });
  35 |     const loginBody = await loginRes.json();
  36 |     const token = loginBody.token;
  37 | 
  38 |     const eventPayload = {
  39 |       title: `Automation Test Event ${Date.now()}`,
  40 |       description: 'Created by an automated Playwright fixture for testing.',
  41 |       category: 'Conference',
  42 |       venue: 'Bangalore International Centre',
  43 |       city: 'Bangalore',
  44 |       eventDate: '2026-09-15T09:00:00.000Z',
  45 |       price: 1500,
  46 |       totalSeats: 500,
  47 |       imageUrl: 'https://example.com/images/automation-event.jpg',
  48 |     };
  49 | 
  50 |     const createRes = await apiContext.post('/api/events', {
  51 |       data: eventPayload,
  52 |       headers: { Authorization: `Bearer ${token}` },
  53 |     });
  54 |     const body = await createRes.json();
  55 |     const event = body.data; // event object is nested under "data"
  56 | 
  57 |     await use(event);
  58 | 
  59 |     // teardown — clean up the event after the test finishes
> 60 |     await apiContext.delete(`/api/events/${event.id}`, {
     |                                                  ^ TypeError: Cannot read properties of undefined (reading 'id')
  61 |       headers: { Authorization: `Bearer ${token}` },
  62 |     });
  63 |     await apiContext.dispose();
  64 |   },
  65 | });
  66 | 
  67 | exports.expect = expect;
```