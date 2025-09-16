# Giới thiệu
Project test cho website e-commerce 
- Môi trường dev: https://pw-practice-dev.playwrightvn.com/
- Môi trường production: https://pw-practice.playwrightvn.com/

# Cấu trúc thư mục
├── README.md                       // Thong tin repo
├── node_modules                    // Folder chua thu vien cua Playwright    
├── package-lock.json
├── package.json
├── playwright.config.ts            // File config Playwright
└── .env            
├── src
│   ├── fixtures                    // Folder chua fixture cua project
│   ├── pom                         // Folder chua pom cua project
│   │   ├── dashboard           
│   │   └── storefront
│   └── utils                       // Folder chua utils function
│       └── string-utils.ts
└── tests                           // Folder chua test script 
    ├── authentication
    └── checkout


# Convention
## Coding convention
- Quy tắc đặt tên biến: `camelCase`
- Quy tắc đặt tên file: `kebab-case`
- Quy tắc đặt tên class: `PascalCase`

- Luôn sử dụng dấu {} dù chỉ có 1 if 
    - Bad:
        ```ts
        if (codition) 
            a = 16;
        ```
    - Good:
         ```ts
        if (codition) {
            a = 16;
        }
        ```
## Branch convention
- Cú pháp: `type/<description>`

## PR convention
- 

## Workflow
- Tạo PR
- Run trên server pass
- Gửi reviewer

## Library convention
- Luôn test các cases trước khi thêm thư viện?
- Cân nhắc xem có thực sự cần thư viện đó không?