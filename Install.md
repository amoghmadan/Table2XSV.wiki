# How to install?
Guide to install the required set of tools.

### How to install basic?
- Install command below installs Table2XSV which is only compatible with XSV and SQLite format by default.
```bash
pip install Table2XSV
```

### Install with Spreadsheet (Excel) support?
- Install command below allows you to install Table2XSV with XSV, SQLite and Excel.
```bash
pip install Table2XSV[excel]
```

### Install with MySQL support?
OS and Tools
  - Windows: https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170
  - Linux: -
    - Debian / Ubuntu: ```sudo apt-get install python3-dev default-libmysqlclient-dev build-essential pkg-config```
    - Red Hat / CentOS: ```sudo yum install python3-devel mysql-devel pkgconfig```
  - macOS (with Homebrew): ```brew install mysql pkg-config```
- Install command below allows you to install Table2XSV with XSV, SQLite and MySQL.
```bash
pip install Table2XSV[mysql]
```

### Install with Neo4j support?
- Install command below allows you to install Table2XSV with XSV, SQLite and Neo4j.
```bash
pip install Table2XSV[neo4j]
```

### Install all supported tools (Excel, MySQL and Neo4j)?
OS and Tools
  - Windows: https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170
  - Linux: -
    - Debian / Ubuntu: ```sudo apt-get install python3-dev default-libmysqlclient-dev build-essential pkg-config```
    - Red Hat / CentOS: ```sudo yum install python3-devel mysql-devel pkgconfig```
  - macOS (with Homebrew): ```brew install mysql pkg-config```
- Install command below allows you to install Table2XSV with XSV, Excel, MySQL, Neo4j and SQLite.
```bash
pip install Table2XSV[all]
```
