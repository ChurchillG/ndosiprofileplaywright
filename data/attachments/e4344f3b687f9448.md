# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: ui/profile-picture-update.spec.ts >> Profile picture update >> user can log in, edit their profile, and upload a new picture
- Location: tests/ui/profile-picture-update.spec.ts:8:7

# Error details

```
Test timeout of 60000ms exceeded.
```

```
Error: locator.waitFor: Test timeout of 60000ms exceeded.
Call log:
  - waiting for getByRole('button', { name: /Menu/i }) to be visible

```

# Page snapshot

```yaml
- generic [ref=e3]:
  - generic [ref=e4]:
    - navigation [ref=e5]:
      - generic [ref=e6]:
        - img "NTA Logo" [ref=e8] [cursor=pointer]
        - generic [ref=e9]:
          - button "🏠 Home" [ref=e10] [cursor=pointer]:
            - generic [ref=e11]: 🏠
            - generic [ref=e12]: Home
          - button "📖 About Us" [ref=e13] [cursor=pointer]:
            - generic [ref=e14]: 📖
            - generic [ref=e15]: About Us
          - button "⭐ Testimonials" [ref=e16] [cursor=pointer]:
            - generic [ref=e17]: ⭐
            - generic [ref=e18]: Testimonials
          - button "👨‍🏫 Mentors" [ref=e19] [cursor=pointer]:
            - generic [ref=e20]: 👨‍🏫
            - generic [ref=e21]: Mentors
          - button "🎓 Graduates" [ref=e22] [cursor=pointer]:
            - generic [ref=e23]: 🎓
            - generic [ref=e24]: Graduates
          - button "📞 Contact Us" [ref=e25] [cursor=pointer]:
            - generic [ref=e26]: 📞
            - generic [ref=e27]: Contact Us
          - button "📚 Learn ▼" [ref=e29] [cursor=pointer]:
            - generic [ref=e30]: 📚
            - generic [ref=e31]: Learn
            - generic [ref=e32]: ▼
          - button "🔗 Connect ▼" [ref=e34] [cursor=pointer]:
            - generic [ref=e35]: 🔗
            - generic [ref=e36]: Connect
            - generic [ref=e37]: ▼
    - main [ref=e38]:
      - generic [ref=e40]:
        - generic [ref=e41]: 🔒
        - heading "Login to Access Learning Materials" [level=2] [ref=e43]
        - textbox "Email" [ref=e44]: gilberttest@gmail.com
        - generic [ref=e45]:
          - textbox "Password" [ref=e46]
          - button "Show password" [ref=e47] [cursor=pointer]
        - button "Login" [active] [ref=e51] [cursor=pointer]
        - button "Forgot Password?" [ref=e53] [cursor=pointer]
        - generic [ref=e54]:
          - text: Don't have an account?
          - button "Sign Up Here" [ref=e55] [cursor=pointer]
  - button "🧪 Test" [ref=e56] [cursor=pointer]
```

# Test source

```ts
  1  | import { Page, Locator, expect } from '@playwright/test';
  2  | 
  3  | /**
  4  |  * BasePage centralizes generic page interactions (navigation, waiting,
  5  |  * clicking, typing) so every Page Object can extend it instead of
  6  |  * repeating Playwright boilerplate.
  7  |  */
  8  | export class BasePage {
  9  |   readonly page: Page;
  10 | 
  11 |   constructor(page: Page) {
  12 |     this.page = page;
  13 |   }
  14 | 
  15 |   async goto(path: string = '/'): Promise<void> {
  16 |     // 'domcontentloaded' instead of the default 'load', so one slow
  17 |     // image/font/third-party request can't stall the whole navigation.
  18 |     await this.page.goto(path, { waitUntil: 'domcontentloaded' });
  19 |   }
  20 | 
  21 |   async click(locator: Locator): Promise<void> {
> 22 |     await locator.waitFor({ state: 'visible' });
     |                   ^ Error: locator.waitFor: Test timeout of 60000ms exceeded.
  23 |     await locator.click();
  24 |   }
  25 | 
  26 |   async fill(locator: Locator, value: string): Promise<void> {
  27 |     await locator.waitFor({ state: 'visible' });
  28 |     await locator.fill(value);
  29 |   }
  30 | 
  31 |   async uploadFile(locator: Locator, filePath: string): Promise<void> {
  32 |     await locator.setInputFiles(filePath);
  33 |   }
  34 | 
  35 |   async waitForVisible(locator: Locator, timeout = 10_000): Promise<void> {
  36 |     await locator.waitFor({ state: 'visible', timeout });
  37 |   }
  38 | 
  39 |   async expectVisible(locator: Locator): Promise<void> {
  40 |     await expect(locator).toBeVisible();
  41 |   }
  42 | 
  43 |   async getText(locator: Locator): Promise<string> {
  44 |     await this.waitForVisible(locator);
  45 |     return (await locator.textContent())?.trim() ?? '';
  46 |   }
  47 | 
  48 |   async currentUrl(): Promise<string> {
  49 |     return this.page.url();
  50 |   }
  51 | }
```