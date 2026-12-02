# Issue Automation Tests

Follow the [automation setup guide](../../docs/README.md#build-from-a-clean-checkout)
to install dependencies. Run the commands below from `scripts/`.

## Unit tests

Run `npm test` for the Jest suite, which includes
[label taxonomy and data model tests](data_models.test.ts). See
[the unit test instructions](../../docs/README.md#run-the-unit-tests) for the
known Jest configuration error.

## Standalone checks

Build first, then run the standalone checks for
[prompt input sanitization](test-prompt-injection.ts) and
[prompt formatting](test-sanitization-integration.ts).

```sh
npm run build
node dist/test/test-prompt-injection.js
node dist/test/test-sanitization-integration.js
```

## Live tests

Run `npm run test:local` to build and run [the smoke test](test-local.ts).
The [Bedrock smoke test instructions](../../docs/README.md#run-the-bedrock-smoke-test)
list the AWS credentials and the optional GitHub settings for duplicate
detection. The [Bash wrapper](test.sh) also builds and runs this smoke test.

With Bedrock credentials configured, you can run the
[workflow component checks](test-workflows.ts) after building.

```sh
node dist/test/test-workflows.js
```
