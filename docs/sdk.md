# TypeScript SDK

Install the package:

```sh
npm install @cognisec/sdk
```

Create a client in a trusted server environment:

```ts
import { CognisecClient } from "@cognisec/sdk";

const client = new CognisecClient({
  apiKey: process.env.COGNISEC_API_KEY!,
});

const models = await client.listModels();
```

Use the SDK README for methods and examples. Keep the key server-side, use a stable request ID only when retrying the same request, and require the account owner to approve any requested asset movement.
