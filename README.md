# TemplateFox Go SDK

Official Go SDK for [TemplateFox](https://templatefox.com) - Generate PDFs from HTML templates via API.

[![Go Reference](https://pkg.go.dev/badge/github.com/TemplateFoxPDF/gosdk.svg)](https://pkg.go.dev/github.com/TemplateFoxPDF/gosdk)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Installation

```bash
go get github.com/TemplateFoxPDF/gosdk
```

## Quick Start

Get your API key from the [dashboard](https://app.templatefox.com/dashboard/api).

```go
package main

import (
    "context"
    "fmt"
    "log"

    templatefox "github.com/TemplateFoxPDF/gosdk"
)

func main() {
    // Initialize the client
    config := templatefox.NewConfiguration()
    config.AddDefaultHeader("x-api-key", "your-api-key")

    client := templatefox.NewAPIClient(config)
    ctx := context.Background()

    // Generate a PDF
    request := templatefox.NewCreatePdfRequest("YOUR_TEMPLATE_ID", map[string]interface{}{
        "name":           "John Doe",
        "invoice_number": "INV-001",
        "total_amount":   150.00,
    })

    response, _, err := client.PDFAPI.CreatePdf(ctx).CreatePdfRequest(*request).Execute()
    if err != nil {
        log.Fatal(err)
    }

    fmt.Printf("PDF URL: %s\n", response.Url)
    fmt.Printf("Credits remaining: %d\n", response.CreditsRemaining)
}
```

## Features

- **Template-based PDF generation** - Create templates with dynamic variables, generate PDFs with your data
- **Signed download URLs** - Each PDF comes back as a signed URL with a configurable expiration
- **S3 integration** - Upload generated PDFs directly to your own S3-compatible storage
- **Context support** - Full context.Context support for cancellation and timeouts

## API Methods

### PDF Generation

```go
request := templatefox.NewCreatePdfRequest("TEMPLATE_ID", map[string]interface{}{
    "name": "John Doe",
})
request.SetExpiration(86400)       // URL expiration in seconds
request.SetFilename("invoice-001") // Custom filename

response, _, err := client.PDFAPI.CreatePdf(ctx).CreatePdfRequest(*request).Execute()
```

The response carries a signed URL: download the file from it. The SDK cannot parse the `binary` export type;
if you need the PDF bytes in the response itself, call the REST API directly with `export_type: "binary"`.

### Templates

```go
// List all templates
templates, _, err := client.TemplatesAPI.ListTemplates(ctx).Execute()
for _, t := range templates.Templates {
    fmt.Printf("%s: %s\n", t.Id, t.Name)
}

// Get template fields
fields, _, err := client.TemplatesAPI.GetTemplateFields(ctx, "TEMPLATE_ID").Execute()
for _, f := range fields {
    fmt.Printf("%s: %s (required: %t)\n", f.Key, f.GetType(), f.GetRequired())
}
```

### Account

```go
// Get account info
account, _, err := client.AccountAPI.GetAccount(ctx).Execute()
fmt.Printf("Credits: %d\n", account.Credits)
fmt.Printf("Email: %s\n", account.GetEmail())

// List transactions (with optional params)
transactions, _, err := client.AccountAPI.ListTransactions(ctx).
    Limit(100).
    Offset(0).
    Execute()
for _, tx := range transactions.Transactions {
    fmt.Printf("%s: %d credits\n", tx.TransactionType, tx.Credits)
}
```

### S3 Integration

```go
// Save S3 configuration
s3Config := templatefox.NewS3ConfigRequest(
    "https://s3.amazonaws.com", // endpoint URL
    "AKIAIOSFODNN7EXAMPLE",     // access key ID
    "my-pdf-bucket",            // bucket name
)
s3Config.SetSecretAccessKey("your-secret-access-key")
s3Config.SetDefaultPrefix("generated/pdfs/")

_, _, err := client.IntegrationsAPI.SaveS3Config(ctx).S3ConfigRequest(*s3Config).Execute()

// Test connection
test, _, err := client.IntegrationsAPI.TestS3Connection(ctx).Execute()
fmt.Printf("Connection: %s\n", test.Message)
```

## Configuration

```go
config := templatefox.NewConfiguration()
config.Servers = templatefox.ServerConfigurations{
    {URL: "https://api.templatefox.com"},
}
config.AddDefaultHeader("x-api-key", os.Getenv("TEMPLATEFOX_API_KEY"))

client := templatefox.NewAPIClient(config)
```

## Error Handling

```go
response, httpResp, err := client.PDFAPI.CreatePdf(ctx).CreatePdfRequest(*request).Execute()

if err != nil {
    if httpResp != nil {
        switch httpResp.StatusCode {
        case 401:
            log.Println("Invalid API key")
        case 402:
            log.Println("Insufficient credits")
        case 403:
            log.Println("Template not found or not accessible with this API key")
        default:
            log.Printf("Error: %v", err)
        }
    } else {
        log.Printf("Error: %v", err)
    }
    return
}
```

## Documentation

- [API Documentation](https://templatefox.com/docs)
- [Swagger UI](https://api.templatefox.com/docs)
- [Get your API key](https://app.templatefox.com/dashboard/api)

## Support

- Email: support@templatefox.com
- Issues: [GitHub Issues](https://github.com/TemplateFoxPDF/gosdk/issues)

## License

MIT License - see [LICENSE](LICENSE) for details.
