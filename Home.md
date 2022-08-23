
`#define no_init_all`  
`#define WIN32_LEAN_AND_MEAN`  
`#define _CRT_SECURE_NO_WARNINGS`  

`#pragma comment( linker, "/subsystem:windows" )`  
`#pragma comment( linker, "/subsystem:console" )`  
`
#pragma comment(linker, "\"/manifestdependency:type='win32' \   
name='Microsoft.Windows.Common-Controls' version='6.0.0.0' \   
processorArchitecture='*' publicKeyToken='6595b64144ccf1df' language='*'\"")`  

| Data Type | Definition | Description |
|---|:---:|---:|
| `BOOL` | int | Boolean variabl true or false |
| `BYTE` | unsigned char | A byte(8 bits) |
| `DWORD` | unsigned long | A 32-bit unsgined integer 0 ~ 4294697295 |
| `FLOAT` | float | A floating-point variable |
| `LPCSTR` | __nullterminated const char | pointer to a constant null-terminated sting of 8-bit(ANSI) characters |
| `FLOAT` |float | A floating-point variable |

