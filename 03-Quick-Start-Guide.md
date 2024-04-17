# `Quick Start Guide`

### `1. Import the Provided Functions` 

Add import for the function you need from the [Module Exports].

```JavaScript
// ESModule import (preferred).
import { getIntegration } from '@bcgov/citz-imb-sso-css-api';

// CommonJS import.
const { getIntegration } = require('@bcgov/citz-imb-sso-css-api');
```

#### `Example:`

```JavaScript
import { getIntegration } from '@bcgov/citz-imb-sso-css-api';

// Log integration details.
console.log(getIntegration());
```

<br />

### `2. Add Environment Variables` 

Add the required environment variables from the [Environment Variables] section.

<br />

[Return Home](https://github.com/bcgov/citz-imb-sso-css-api/wiki)  
[Previous Page - Installing the Package](https://github.com/bcgov/citz-imb-sso-css-api/wiki/02-Installing-the-Package)  
[Next Page - Environment Variables](https://github.com/bcgov/citz-imb-sso-css-api/wiki/04-Environment-Variables)

<!-- Link References -->
[Environment Variables]: https://github.com/bcgov/citz-imb-sso-css-api/wiki/04-Environment-Variables
[Module Exports]: https://github.com/bcgov/citz-imb-sso-css-api/wiki/08-Module-Exports