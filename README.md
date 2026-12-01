<div align="center">

<img src=".github/readme/header.svg" width="100%" alt="Quality Assurance with Chai: freeCodeCamp"/>

[![Tests](https://github.com/AMluisXVI/fcc-qa-mochachai/actions/workflows/tests.yml/badge.svg)](https://github.com/AMluisXVI/fcc-qa-mochachai/actions/workflows/tests.yml) ![Mocha](https://img.shields.io/badge/Mocha-000000?style=flat-square&logo=mocha&logoColor=8D6748) ![Chai](https://img.shields.io/badge/Chai-000000?style=flat-square&logo=chai&logoColor=A30701) ![chai-http](https://img.shields.io/badge/chai--http-integration-ff7ac6?style=flat-square&labelColor=000000) ![Zombie.js](https://img.shields.io/badge/Zombie.js-headless_browser-8b949e?style=flat-square&labelColor=000000) ![Node.js](https://img.shields.io/badge/Node.js-000000?style=flat-square&logo=nodedotjs&logoColor=339933)

</div>

Mis soluciones a los 25 retos de **Quality Assurance and Testing with Chai** del certificado Quality Assurance de freeCodeCamp: pruebas unitarias con las aserciones de Chai, pruebas de integración de una API con `chai-http` y pruebas funcionales con un navegador headless.

My solutions to the 25 **Quality Assurance and Testing with Chai** challenges of the freeCodeCamp Quality Assurance certificate: unit tests with Chai assertions, API integration tests with `chai-http`, and functional tests with a headless browser.

<a id="qué-se-prueba--what-is-tested"></a>
<img src=".github/readme/s01.svg" width="100%" alt="Qué se prueba / What is tested"/>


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

<a id="ejecutar--run"></a>
<img src=".github/readme/s02.svg" width="100%" alt="Ejecutar / Run"/>


```bash
npm install
npm test         # runs the 25 unit and functional tests (Mocha + Chai + Zombie.js)
npm start        # starts the server; the fCC test runner executes the suites
```

GitHub Actions ejecuta `npm test` en cada push y pull request. / GitHub Actions runs `npm test` on every push and pull request.

<a id="estructura--structure"></a>
<img src=".github/readme/s03.svg" width="100%" alt="Estructura / Structure"/>


```
├── server.js                 # Express app under test
├── tests/
│   ├── 1_unit-tests.js       # Chai assertion exercises
│   └── 2_functional-tests.js # chai-http + headless browser
├── test-runner.js            # Mocha runner used by freeCodeCamp
└── views/, public/           # HTML form used by the functional tests
```

Basado en el boilerplate oficial de freeCodeCamp. / Based on the official freeCodeCamp boilerplate.

<br>

<div align="center">

<a href="https://github.com/AMluisXVI"><img src="https://img.shields.io/badge/MORE_PROJECTS-000000?style=flat-square&logo=github&logoColor=e6edf3"/></a>
<a href="https://amluisxvi.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-000000?style=flat-square&logo=googlechrome&logoColor=ffb86c"/></a>
<a href="https://www.linkedin.com/in/amluis16/"><img src="https://img.shields.io/badge/LINKEDIN-000000?style=flat-square&logo=linkedin&logoColor=58a6ff"/></a>

<br><br>
<img src=".github/readme/footer.svg" width="100%"/>

</div>
