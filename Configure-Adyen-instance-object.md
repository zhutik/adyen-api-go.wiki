This code shows how to configure basic Adyen instance

```go
import "github.com/zhutik/adyen-api-go"

instance := adyen.New(
    adyen.Testing,            // supports adyen.Testing or adyen.Production
    "ADYEN_USERNAME",         // API account username
    "ADYEN_PASSWORD",         // API account password
    "ADYEN_CLIENT_TOKEN",     // Client token for frontend encryption
    "ADYEN_MERCHANT_ACCOUNT", // Selected merchant account
)
```

By default, library uses EUR as a default currency, to change that use `SetCurrency` method

```go
instance.SetCurrency("CHF")
```

`instance` object is used to perform transactions and all the interactions with Adyen API
To get extra details about requests and responses from API is possible to attach `logger`

```go
// File logger example, instance of any Logger interface is supported
Logger = log.New(os.Stdout, "Tes Adyen Prefix: ", log.Ldate|log.Ltime|log.Lshortfile)

instance.AttachLogger(Logger)
```