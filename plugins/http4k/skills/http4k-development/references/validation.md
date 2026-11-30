---
module: http4k-validation
license: Apache-2.0
---

# http4k-validation Reference

Message-carrying request validation for lenses, built on values4k (`dev.forkhandles.values`). values4k supplies `Validator<T>`, constraints (`email()`, `min()`, `notBlank()`, `pattern()`) and combinators (`and`, `or`, `allOf`). This module attaches them to lenses and renders failures as HTTP responses.

```kotlin
implementation("org.http4k:http4k-validation")
```

## Validating lenses

```kotlin
val email = Query.required("email").validated(email())
val age = Query.int().required("age").validated(min(18))
val id = Path.int().of("id").validated(min(1))
val code = Header.required("X-Code").validated(pattern("\\d+"))
```

Works on any `Lens` and on `BodyLens`. A violation throws `LensFailure` whose `target` is the values4k `Problem`. Normal lens failures are mapped too: missing -> `Missing`, parse failure -> `Invalid`, bad content type -> `Unsupported`.

Compose field validators on an object (e.g. an auto-marshalled body):

```kotlin
Body.auto<CreateUser>().toLens().validated(
    allOf(
        CreateUser::name validated notBlank(),
        CreateUser::email validated email(),
        CreateUser::age validated min(18)
    )
)
```

## Rendering failures

```kotlin
val app = ServerFilters.CatchValidationFailure().then(handler)
```

Defaults: `Unsupported` -> 415, everything else -> 400, body is the joined messages (`ProblemRenderer.Text`). Customise:

```kotlin
ServerFilters.CatchValidationFailure(
    statusFor = { if (it.constraint == Constraint.Unsupported) UNSUPPORTED_MEDIA_TYPE else BAD_REQUEST },
    renderer = ProblemRenderer.Rfc9457(
        Body.auto<ProblemDetails>().toLens(),
        type = Uri.of("https://api.example.com/problems/validation-error")
    )
).then(handler)
```

`ProblemRenderer.Rfc9457` emits `application/problem+json` (`type`, `title`, `status`, `instance`, `invalidParams[{name, reason, value}]`). `type` defaults to `about:blank`; use a URI on your own domain.

## Gotchas

- `CatchValidationFailure` must wrap the handlers that use the lenses; it rethrows `LensFailure`s whose target is a `Response`.
- `Rfc9457` needs a `BiDiBodyLens<ProblemDetails>` from a format module (e.g. Jackson `auto`), so add one to the project.
- `validated(...)` here (lens extension) differs from values4k's `Property validated Validator` infix used inside `allOf`.
