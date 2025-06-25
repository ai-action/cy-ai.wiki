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
