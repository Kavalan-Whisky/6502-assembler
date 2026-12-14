# 6502 組譯器與模擬 6502 Assembler

兩階段（two-pass）6502 組譯器 + 週期精確 CPU 核心，單一 `index.html`、零外部相依。

- 151 個官方 opcode、13 種定址模式；標籤、常數、`.org` / `.byte` / `.word` / `.text` / `.fill`、`<label` / `>label` 運算式。
- CPU：頁跨越與分支週期懲罰、NMOS BCD 模式、JMP 間接頁邊界 bug、零頁回繞、IRQ（可遮罩）/ NMI / BRK（B 旗標）/ RTI / RTS。
- 內建範例：費氏數列、乘法、BCD、字串複製、中斷處理；可單步/連續執行，檢視暫存器、旗標、記憶體與組譯清單。
- `window.__app` 暴露 `assemble`、`CPU`、`disassemble` 等核心邏輯供測試。

免責聲明：非營利教育用途之模擬教學工具，與 MOS Technology / Western Design Center 無關。
