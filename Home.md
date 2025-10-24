![Tharga.Depend Logo](https://raw.githubusercontent.com/Tharga/Depend/master/Resources/icon.png)

# 🧩 Tharga.Depend  

**Tharga.Depend** is a command-line tool that analyzes and visualizes dependencies across multiple .NET Git repositories.  
It helps developers and DevOps teams understand project relationships, detect outdated NuGet packages, and determine the correct build or update order.

---

## 🚀 Key Features

- 🔍 **Repository scanning** – Automatically finds all `.csproj` files in multiple Git repositories.  
- 🌳 **Dependency tree** – Displays project-to-project and NuGet package relationships.  
- ⚙️ **Build order** – Calculates the correct order to build and update projects.  
- 🧩 **Version comparison** – Detects mismatched or outdated package versions.  
- 🕹️ **Flexible output** – View dependencies grouped by repo or ordered by build sequence.  
- 🧠 **Usage analysis** – Show which projects use or reference others (`--project-usages`, `--repo-usages`).  

---

## 💻 Installation

### 🟦 Install via Chocolatey (recommended)

To install **Tharga.Depend** using [Chocolatey](https://community.chocolatey.org/):

    choco install depend

To upgrade to the latest version:

    choco upgrade depend

Chocolatey will add `depend.exe` to your PATH automatically, making it available from any terminal.

---

## 🧭 Usage

Run `depend` followed by the root folder containing your Git repositories:

    depend C:\dev

Show dependencies in build order:

    depend C:\dev --output dependency

Show full details including NuGet packages:

    depend C:\dev -v full

Filter to a specific project:

    depend C:\dev -v full --project Tharga.MongoDB

Exclude test projects or folders:

    depend C:\dev --exclude .Tests

Only show NuGet-packable projects:

    depend C:\dev --only-packable

---

## ⚙️ Command Options

| Option | Description |
|---------|--------------|
| `--output, -o` | Output mode (`list`, `dependency`) |
| `--view, -v` | Display detail level (`default`, `full`, `repo-only`, `project-only`) |
| `--project, -p` | Filter results to a single project |
| `--repo-deps, -rd` | Show repository dependencies |
| `--repo-usages, -ru` | Show repository usages |
| `--project-deps, -pd` | Show project dependencies |
| `--project-usages, -pu` | Show project usages |
| `--exclude, -x <pattern>` | Exclude projects containing this text (e.g., `.Tests`) |
| `--only-packable, -n` | Show only NuGet-packable projects |
| `--help, -h` | Display help information |

Run `depend --help` for a complete list of parameters.

---

## 🎨 Output Legend

| Color | Meaning |
|--------|----------|
| 🟩 Green | Repository name |
| 🟨 Yellow | Project name |
| 🩶 Gray | Information lines (“Used by”, “Dependencies”) |
| 🟪 Dark gray | Package reference |
| 🟧 Dark yellow | Project dependency |
| 🟥 Red | Outdated or mismatched version |

---

## 🧾 Exit Codes

| Code | Meaning |
|------|----------|
| 0 | Success |
| 1 | Invalid or missing path |
| 2 | Unknown output type |
| 3 | Circular dependency detected |
| 99 | Unhandled error occurred |

---

## 📦 Example Output

    - [0] Toolkit/Core (references 2 repos, used by 4 repos)
      - [1] Tharga.Core [Tharga.Core] (references 1 project, used by 3 projects)
      - [1] Tharga.Logging [Tharga.Logging] (used by 1 project)

---

## 🔍 Example Scenarios

### Detecting outdated packages

Run with verbose mode to identify older versions across your repositories:

    depend C:\dev -v full

Packages using outdated versions will appear in **red**, showing the latest known version.

### Finding dependency order

Use the dependency output to determine the correct sequence for updating or building projects:

    depend C:\dev --output dependency

### Analyzing usage relationships

View which projects or repositories depend on others:

    depend C:\dev -ru -pu

---

## 🧠 Tips & Best Practices

- Run `depend` at the **root of your Git workspace** to scan all repositories.  
- Combine `--output dependency` with `--view full` to see both project and NuGet-level dependencies.  
- Use `--exclude .Tests` to simplify the graph when focusing on production assemblies.  
- The tool outputs a **deterministic order**, ideal for CI/CD pipelines that need consistent dependency resolution.

---

## 🧰 License

This project is licensed under the [Apache License 2.0](https://github.com/Tharga/Depend/blob/master/LICENSE).  
You are free to use, modify, and distribute this tool in accordance with the license terms.

---

## 🧩 Development

To build the project locally:

    git clone https://github.com/Tharga/Depend.git
    cd Depend
    dotnet build -c Release

To run directly:

    dotnet run --project Tharga.Depend/Tharga.Depend.csproj -- C:\dev

---

## 🧠 Contributing

Contributions are welcome!  
If you discover a bug, have a feature request, or want to contribute improvements:

1. Fork the repository at [github.com/Tharga/Depend](https://github.com/Tharga/Depend)  
2. Create a feature branch  
3. Submit a pull request  

You can also open an [issue](https://github.com/Tharga/Depend/issues) for discussion or bug reports.

---

## 📡 Links

- 📘 [Source Code](https://github.com/Tharga/Depend)
- 📦 [Chocolatey Package](https://community.chocolatey.org/packages/depend)
- 🧠 [Issues & Suggestions](https://github.com/Tharga/Depend/issues)
- 💬 [Discussions](https://github.com/Tharga/Depend/discussions)
- 🧾 [License](https://github.com/Tharga/Depend/blob/master/LICENSE)

---

## 🏁 About

**Tharga.Depend** is part of the Tharga developer tools collection, created by **Daniel Bohlin** / **Thargelion AB**.  
It aims to simplify managing complex .NET solutions spread across multiple Git repositories — making dependency management and update planning effortless.
