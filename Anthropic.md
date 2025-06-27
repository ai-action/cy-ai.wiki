## Install

[NPM](https://www.npmjs.com/package/@langchain/anthropic):

```sh
npm install @langchain/anthropic --save-dev
```

[Yarn](https://yarnpkg.com/package/@langchain/anthropic):

```sh
yarn add @langchain/anthropic --dev
```

## API Key

Create `cypress.env.json`:

```sh
touch cypress.env.json
```

Set your Anthropic API key:

```json
{
  "ANTHROPIC_API_KEY": "sk-ant-api..."
}
```

## Code

Set the LLM with [`cy.aiConfig`](https://github.com/ai-action/cy-ai#cyaiconfig):

```ts
import { ChatAnthropic } from '@langchain/anthropic'
import { prompt } from 'cy-ai'

const llm = new ChatAnthropic({
  model: 'claude-sonnet-4-0',
  apiKey: Cypress.env('ANTHROPIC_API_KEY'),
})

const chain = prompt.pipe(llm)

before(() => {
  cy.aiConfig({ llm: chain });
})
```

Write your test:

```js
it('visits example.com', () => {
  cy.visit('/')
  cy.ai('see heading "Example Domain"')
})
```
