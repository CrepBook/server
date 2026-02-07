# Server

## Contributing
See our guidelines: https://github.com/CrepBook/.github/blob/main/CONTRIBUTING.md


## Good file structure

```
server/
├── CMakeLists.txt                    # Root CMake configuration
├── README.md
├── LICENSE
├── .gitignore
├── .clang-format                     # Code formatting rules
├── .clang-tidy                       # Static analysis config
│
├── cmake/                            # CMake modules
│   ├── CompilerWarnings.cmake
│   ├── Dependencies.cmake
│   └── StaticAnalyzers.cmake
│
├── include/                          # Public headers
│   └── secure_storage/
│       ├── core/
│       │   ├── storage_engine.hpp
│       │   ├── file_entry.hpp
│       │   └── vault.hpp
│       │
│       ├── crypto/
│       │   ├── encryptor.hpp
│       │   ├── decryptor.hpp
│       │   ├── key_manager.hpp
│       │   ├── hash.hpp
│       │   └── secure_memory.hpp
│       │
│       ├── auth/
│       │   ├── authenticator.hpp
│       │   ├── session.hpp
│       │   └── credentials.hpp
│       │
│       ├── io/
│       │   ├── file_handler.hpp
│       │   ├── secure_file_stream.hpp
│       │   └── path_utils.hpp
│       │
│       ├── db/
│       │   ├── database.hpp
│       │   ├── index_manager.hpp
│       │   └── metadata_store.hpp
│       │
│       ├── utils/
│       │   ├── logger.hpp
│       │   ├── config.hpp
│       │   ├── error_codes.hpp
│       │   ├── result.hpp
│       │   └── string_utils.hpp
│       │
│       └── secure_storage.hpp        # Main include header
│
├── src/                              # Implementation files
│   ├── CMakeLists.txt
│   │
│   ├── core/
│   │   ├── storage_engine.cpp
│   │   ├── file_entry.cpp
│   │   └── vault.cpp
│   │
│   ├── crypto/
│   │   ├── encryptor.cpp
│   │   ├── decryptor.cpp
│   │   ├── key_manager.cpp
│   │   ├── hash.cpp
│   │   └── secure_memory.cpp
│   │
│   ├── auth/
│   │   ├── authenticator.cpp
│   │   ├── session.cpp
│   │   └── credentials.cpp
│   │
│   ├── io/
│   │   ├── file_handler.cpp
│   │   ├── secure_file_stream.cpp
│   │   └── path_utils.cpp
│   │
│   ├── db/
│   │   ├── database.cpp
│   │   ├── index_manager.cpp
│   │   └── metadata_store.cpp
│   │
│   └── utils/
│       ├── logger.cpp
│       ├── config.cpp
│       └── string_utils.cpp
│
├── app/                              # Application entry points
│   ├── CMakeLists.txt
│   ├── cli/                          # Command-line interface
│   │   ├── main.cpp
│   │   ├── cli_app.hpp
│   │   ├── cli_app.cpp
│   │   └── commands/
│   │       ├── command_base.hpp
│   │       ├── add_command.cpp
│   │       ├── get_command.cpp
│   │       ├── list_command.cpp
│   │       ├── delete_command.cpp
│   │       └── export_command.cpp
│   │
│   └── gui/                          # GUI (optional - Qt/wxWidgets)
│       ├── main.cpp
│       └── windows/
│           ├── main_window.hpp
│           └── main_window.cpp
│
├── tests/                            # Test files
│   ├── CMakeLists.txt
│   ├── unit/
│   │   ├── crypto/
│   │   │   ├── test_encryptor.cpp
│   │   │   ├── test_key_manager.cpp
│   │   │   └── test_hash.cpp
│   │   │
│   │   ├── auth/
│   │   │   └── test_authenticator.cpp
│   │   │
│   │   ├── core/
│   │   │   ├── test_storage_engine.cpp
│   │   │   └── test_vault.cpp
│   │   │
│   │   └── io/
│   │       └── test_file_handler.cpp
│   │
│   ├── integration/
│   │   ├── test_full_workflow.cpp
│   │   └── test_encryption_roundtrip.cpp
│   │
│   └── fixtures/                     # Test data
│       └── sample_files/
│
├── third_party/                      # External dependencies
│   ├── CMakeLists.txt
│   └── README.md                     # Instructions for deps
│
├── docs/                             # Documentation
│   ├── architecture.md
│   ├── security_model.md
│   ├── api_reference.md
│   └── images/
│
├── scripts/                          # Build/utility scripts
│   ├── build.sh
│   ├── build.bat
│   ├── run_tests.sh
│   └── generate_keys.sh
│
└── config/                           # Configuration files
    ├── default_config.json
    └── logging.json
```
