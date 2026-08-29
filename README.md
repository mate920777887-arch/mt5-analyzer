// 专门适配 MT5 实盘 HTML 报告的解析逻辑
function parseHTMLReport(htmlText) {
    const parser = new DOMParser();
    const doc = parser.parseFromString(htmlText, 'text/html');
    const rows = doc.querySelectorAll('tr');
    
    rawOrders = [];
    const symbols = new Set();

    rows.forEach(row => {
        const cells = Array.from(row.querySelectorAll('td')).map(c => c.innerText.trim());
        
        // MT5 实盘 Positions 表格通常包含 13-15 列
        // 典型格式: Open Time | Position | Symbol | Type (buy/sell) | Volume | Price | S/L | T/P | Close Time | Price | Commission | Swap | Profit
        if (cells.length >= 10) {
            const type = cells[3]?.toLowerCase();
            if (type === 'buy' || type === 'sell') {
                const symbol = cells[2] || 'UNKNOWN';
                const volume = parseFloat(cells[4]) || 0;
                // 获取表格倒数第一列（Profit 纯盈亏）和隔夜费/手续费
                const profitStr = cells[cells.length - 1].replace(/\s/g, '').replace(/,/g, '');
                const profit = parseFloat(profitStr);

                if (!isNaN(profit)) {
                    symbols.add(symbol);
                    rawOrders.push({
                        openTime: cells[0],
                        closeTime: cells[8] || cells[0],
                        symbol: symbol,
                        type: type,
                        volume: volume,
                        profit: profit
                    });
                }
            }
        }
    });

    renderSymbolButtons(Array.from(symbols));
    applyFiltersAndRender();
}
