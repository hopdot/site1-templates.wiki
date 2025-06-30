`// HCOINX Slots – Meme Coin Edition (main.js)

const symbols = ["🍒", "🍋", "🍊", "🍇", "⭐", "🍉"];

function validateWallet(wallet) {
    return typeof wallet === 'string' && wallet.trim().length >= 20;
}

function chooseCoin(choice) {
    switch (choice) {
        case "1": return "DOGE";
        case "2": return "SHIB";
        case "3": return "PEPE";
        default: return null;
    }
}

function spinReels() {
    return [
        symbols[Math.floor(Math.random() * symbols.length)],
        symbols[Math.floor(Math.random() * symbols.length)],
        symbols[Math.floor(Math.random() * symbols.length)],
    ];
}

function isJackpot(reels) {
    return reels[0] === reels[1] && reels[1] === reels[2];
}

function playSlotMachine(wallet, coin) {
    console.log("\nSpinning reels...\n");
    const reels = spinReels();
    console.log(`[ ${reels[0]} | ${reels[1]} | ${reels[2]} ]\n`);

    if (isJackpot(reels)) {
        console.log(`🎉 JACKPOT! Paid out in ${coin}.\nTx sent to: ${wallet}`);
        // TODO: Add blockchain transaction logic here
    } else {
        console.log("Try again!");
    }
}

// Example usage (for Node.js or browser with input integration)
function startGame() {
    const wallet = prompt("Enter Wallet Address: ");
    if (!validateWallet(wallet)) {
        console.log("Invalid wallet address.");
        return;
    }

    console.log("Choose Meme Coin:");
    console.log("1. Dogecoin (DOGE)");
    console.log("2. Shiba Inu (SHIB)");
    console.log("3. Pepe (PEPE)");
    const coinChoice = prompt("Select coin (1-3): ");
    const coin = chooseCoin(coinChoice);

    if (!coin) {
        console.log("Invalid coin selection.");
        return;
    }

    playSlotMachine(wallet, coin);
}

// Uncomment this line if you're running in Node.js with a prompt library like 'prompt-sync'
// startGame();
`