# Quality Assurance with Chai: freeCodeCamp

![Mocha](https://img.shields.io/badge/Mocha-8D6748?style=flat-square&logo=mocha&logoColor=white)
![Chai](https://img.shields.io/badge/Chai-A30701?style=flat-square&logo=chai&logoColor=white)
![chai-http](https://img.shields.io/badge/chai--http-integration-ff7ac6?style=flat-square)
![Zombie.js](https://img.shields.io/badge/Zombie.js-headless_browser-4b5563?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)

Mis soluciones a los 25 retos de **Quality Assurance and Testing with Chai** del certificado Quality Assurance de freeCodeCamp: pruebas unitarias con las aserciones de Chai, pruebas de integración de una API con `chai-http` y pruebas funcionales con un navegador headless.

My solutions to the 25 **Quality Assurance and Testing with Chai** challenges of the freeCodeCamp Quality Assurance certificate: unit tests with Chai assertions, API integration tests with `chai-http`, and functional tests with a headless browser.

## Qué se prueba / What is tested

| Suite | Tests | Técnicas / Techniques |
|---|:---:|---|
| Basic assertions | 4 | `isNull`, `isDefined`, `isOk`, `isTrue` |
| Equality | 3 | `equal`, `strictEqual`, `deepEqual` |
| Comparisons | 3 | `isAbove`, `isAtMost`, `approximately` |
| Arrays | 2 | `isArray`, `include` |
| Strings | 3 | `isString`, `include`, `match` (regex) |
| Objects | 3 | `property`, `typeOf`, `instanceOf` |
| Integration (`chai-http`) | 4 | `GET /hello` with and without query, `PUT /travellers` with JSON body |
| Functional (headless browser) | 3 | Filling and submitting an HTML form, checking the rendered result |

Total: **25 tests** in `tests/1_unit-tests.js` and `tests/2_functional-tests.js`.

## Ejecutar / Run

```bash
npm install
npm start        # starts the server; the fCC test runner executes the suites
```

## Estructura / Structure

```
├── server.js                 # Express app under test
├── tests/
│   ├── 1_unit-tests.js       # Chai assertion exercises
│   └── 2_functional-tests.js # chai-http + headless browser
├── test-runner.js            # Mocha runner used by freeCodeCamp
└── views/, public/           # HTML form used by the functional tests
```

Basado en el boilerplate oficial de freeCodeCamp. / Based on the official freeCodeCamp boilerplate.
