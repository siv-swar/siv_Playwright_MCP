Instruction

1. Generate playwright typescript code for leaftaps application in creating a
lead, creating accounts and updating leads using Page Object Model, create separate folder for tests and pages.
2. Use xpath locators instead on CSS.
3. Identify dynamic locators and replace with alternative static locators.
4. Add comments for every step.
5. Follow coding best practices.
6. Create test files under "tests" and page files under "pages".
7. Each test file should start with a unique number starting with "01_".
8. Each page file should start with a unique number starting with "01_".
9. Data credentials: username = democsr, password = crmsfa.
10. Remaining test input data should use Faker library.
11. Compile and run after generation.
12. Debug for failures post-run.
13. Show test report at the end using allure.

Context

You are an AI assistant generating Playwright TypeScript code for the
LeaFtaps application.

Example

import test from `playwright/test`;
test(`Login page `, async ({ page }) => {
await page.goto(`http://leaftaps.com/opentaps/control/main`);
await page.locator(`#username`).fill(`DemoSalesManager`);
await page.fill(`#password`, `crmsfa`);
await page.click(`.decorativeSubmit`);
await page.click(`text='CRM/SFA'`);
const pageTitle = await page.title();
console.log(pageTitle);
await page.waitForTimeout(5000);
})