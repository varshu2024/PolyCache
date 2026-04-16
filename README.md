# 📦 PolyCache

[![NuGet Version](https://img.shields.io/nuget/v/PolyCache.svg?style=flat-square&logo=nuget)](https://www.nuget.org/packages/PolyCache/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![.NET Core](https://img.shields.io/badge/.NET-8.0+-512BD4.svg?style=flat-square&logo=dotnet)](https://dotnet.microsoft.com/download)
[![Downloads](https://img.shields.io/nuget/dt/PolyCache.svg?style=flat-square)](https://www.nuget.org/packages/PolyCache/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Repository-1817C7?style=flat-square&logo=github)](https://github.com/varshu2024/PolyCache)

**PolyCache** is a premium, high-performance distributed cache management library for .NET applications. It provides a unified, enterprise-grade abstraction layer over multiple caching providers, enabling developers to switch between In-Memory, Redis, and SQL Server backends with zero code changes.

---

## 🚀 Key Features

- **Unified API**: Harness the power of `IStaticCacheManager` for a consistent developer experience across all providers.
- **Multi-Backend Support**: Out-of-the-box integration with **Redis**, **In-Memory**, and **SQL Server**.
- **Smart Lifetime Management**: Centralized configuration for default, short-term, and resource-specific cache durations.
- **Enterprise Ready**: Designed for high-concurrency environments with built-in support for distributed locking and thread-safe operations.
- **Plug-and-Play**: Minimal setup required with seamless Dependency Injection (DI) registration.

---

## 🏗️ Architecture

PolyCache acts as an intelligent orchestration layer between your application logic and the underlying storage engines.

```mermaid
graph TD
    subgraph Client Application
        App[Business Logic / Services]
    end

    subgraph Core Framework
        API[IStaticCacheManager]
        Manager[Cache Management Engine]
    end

    subgraph Storage Backends
        Mem[In-Memory Cache]
        Redis[(Redis Distributed)]
        SQL[(SQL Server Persistence)]
    end

    App --> API
    API --> Manager
    Manager --> Mem
    Manager --> Redis
    Manager --> SQL
```

---

## 🛠️ Getting Started

### Installation

Install the package via NuGet Package Manager or .NET CLI:

```bash
dotnet add package PolyCache
```

### 1. Dependency Injection Registration

Register PolyCache in your `Program.cs` or `Startup.cs`:

```csharp
// Register PolyCache with the configuration system
builder.Services.AddPolyCache(builder.Configuration);
```

### 2. Configuration (`appsettings.json`)

Define your caching strategy and provider settings:

```json
{
  "CacheConfig": {
    "DefaultCacheTime": 60,
    "ShortTermCacheTime": 5,
    "BundledFilesCacheTime": 120
  },
  "DistributedCacheConfig": {
    "Enabled": true,
    "DistributedCacheType": "redis",
    "ConnectionString": "localhost:6379,password=your_password,ssl=false",
    "SchemaName": "dbo",
    "TableName": "CacheLog"
  }
}
```

---

## 💻 Usage Example

Inject `IStaticCacheManager` into your services to perform high-speed caching operations:

```csharp
public class ProductService
{
    private readonly IStaticCacheManager _cacheManager;

    public ProductService(IStaticCacheManager cacheManager)
    {
        _cacheManager = cacheManager;
    }

    public async Task<Product> GetProductByIdAsync(int id)
    {
        var cacheKey = new CacheKey($"product_{id}");
        
        // Retrieve from cache or fetch from DB and store
        return await _cacheManager.GetAsync(cacheKey, async () => 
        {
            return await _dbRepository.GetByIdAsync(id);
        });
    }
}
```

---

## 🐳 Docker Support (Redis)

To quickly spin up a Redis instance for development, use the provided Docker Compose configuration:

```bash
docker-compose -f redis-docker-compose.yml up -d
```

---

## 📜 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<p align="center">
  Developed with ❤️ for the .NET Community
</p>
