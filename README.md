# sample-network-nslookup

[![Build & Test](https://github.com/gordon-hung/sample-network-nslookup/actions/workflows/build.yml/badge.svg)](https://github.com/gordon-hung/sample-network-nslookup/actions/workflows/build.yml) [![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-blue)](https://deepwiki.com/gordon-hung/sample-network-nslookup) [![codecov](https://codecov.io/gh/gordon-hung/sample-network-nslookup/graph/badge.svg)](https://codecov.io/gh/gordon-hung/sample-network-nslookup) [![Quality gate status](https://sonarcloud.io/api/project_badges/measure?project=gordon-hung_sample-network-nslookup&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=gordon-hung_sample-network-nslookup) [![OSV-Scanner](https://github.com/gordon-hung/sample-network-nslookup/actions/workflows/osv-scanner.yml/badge.svg)](https://github.com/gordon-hung/sample-network-nslookup/actions/workflows/osv-scanner.yml)

**English** | [繁體中文](README.zh-TW.md)

An ASP.NET Core Web API that works like the `nslookup` command: it queries the Domain Name System (DNS) for a domain and returns the matching records. DNS queries are made with [DnsClient.NET](https://dnsclient.michaco.net/).

`nslookup` displays information that you can use to diagnose DNS infrastructure:

```sh
nslookup [exit | finger | help | ls | lserver | root | server | set | view] [options]
nslookup google.com
```

## Tech stack

- .NET 11 / ASP.NET Core Web API
- DnsClient (`ILookupClient`)
- Swagger UI (Swashbuckle)
- xUnit and NSubstitute

## Project structure

| Project | Responsibility |
|---|---|
| `SampleNsLookup` | Web API. `NslookupController` queries DNS through `ILookupClient`; `InfoController` returns host information. |
| `SampleNsLookup.UnitTest` | Unit tests for the controllers. DNS answers are faked with NSubstitute, so no network access is needed. |

## API

| Method | Route | Description |
|---|---|---|
| GET | `/api/nslookup/{domain}?queryType=A` | Streams every answer record of `domain` (A, AAAA, MX, CNAME...). `queryType` is a DnsClient `QueryType` name (`A`, `AAAA`, `MX`...). Returns `UnKnown 找不到 {domain}: Non-existent domain` when nothing is found. |
| GET | `/api/info` | Machine name, host name, host IP, environment, OS version and processor count. |
| GET | `/healthz` | Health check. |

## Getting started

Prerequisite: [.NET 11 SDK](https://dotnet.microsoft.com/download).

```bash
dotnet restore
dotnet build
dotnet test
dotnet run --project SampleNsLookup
```

Open `/swagger` to try the API, or use `SampleNsLookup/SampleNsLookup.http`.

## For AI agents

See [AGENTS.md](AGENTS.md) for repository conventions and commands.
