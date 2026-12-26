# config

A reusable Go library for loading application configuration and reading secrets from files.

`config` provides common configuration and secret-handling abstractions used across Dockloud services. It helps keep configuration loading consistent and avoids duplicating infrastructure-related code in individual services.

## Features

- Generic configuration handler interface.
- Configuration file loading using [Viper](https://github.com/spf13/viper).
- Support for different configuration formats supported by Viper.
- Docker secrets file reader.
- Configurable secrets directory through the `SECRETS_DIR` environment variable.
- Secret name validation to prevent path traversal.

## Packages

| Package | Responsibility |
| --- | --- |
| `pkg/config` | Configuration loading interfaces and Viper implementation. |
| `pkg/secret` | Secret handling interfaces and Docker secrets implementation. |

## Usage

### Loading Configuration

Define a configuration structure:

```go
type AppConfig struct {
    Server struct {
        Port int
    }
    Database struct {
        Host     string
        Port     int
        User     string
        Password string
    }
}
```

Create a Viper handler and load the configuration:

```go
handler := config.NewViperHandler[AppConfig](
    "./config",
    "app",
    "yaml",
)

cfg, err := handler.GetConfig()
if err != nil {
    return err
}
```

The handler reads the specified configuration file and unmarshals its contents into the provided Go type.

### Reading Docker Secrets

Create a Docker secrets handler:

```go
secretHandler := secret.NewDockerHandler()

dbPassword, err := secretHandler.ReadSecret("db_password")
if err != nil {
    return err
}
```

By default, secrets are read from `/run/secrets`.

To use a different directory, set the `SECRETS_DIR` environment variable:

```bash
export SECRETS_DIR=./secrets
```

Secret names must refer to individual files within the configured directory. Path traversal attempts are rejected.

## Requirements

- Go 1.27 or later.
- `github.com/spf13/viper`

## License

See the repository's license file.
