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

```bash
choco install depend
