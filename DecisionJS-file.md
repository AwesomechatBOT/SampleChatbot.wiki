// Define the decision tree structure
const decisionTree = {
    "greeting": {
        response: "Hi there! How can I assist you today?",
        options: [
            { text: "Technical Support", next: "tech_support" },
            { text: "Customer Service", next: "customer_service" },
            { text: "Product Information", next: "product_info" }
        ]
    },
    "tech_support": {
        response: "You've selected Technical Support. Please choose an option:",
        options: [
            { text: "Troubleshooting", next: "troubleshooting" },
            { text: "Software Updates", next: "software_updates" }
        ]
    },
    "customer_service": {
        response: "You've selected Customer Service. Please select an option:",
        options: [
            { text: "Billing", next: "billing" },
            { text: "Account Management", next: "account_management" }
        ]
    },
    "product_info": {
        response: "You've selected Product Information. What would you like to know?",
        options: [
            { text: "Pricing", next: "pricing" },
            { text: "Features", next: "features" }
        ]
    },
    "troubleshooting": {
        response: "Please describe your technical issue so I can help you resolve it.",
        options: []
    },
    "software_updates": {
        response: "Are you looking for the latest software updates or assistance with installing them?",
        options: []
    },
    "billing": {
        response: "Please provide your billing query.",
        options: [
            { text: "www.google.com",next:""}
        ]
    },
    "account_management": {
        response: "Would you like to update your personal details or change your password?",
        options: []
    },
    "pricing": {
        response: "Our products start at $199. Would you like more details?",
        options: []
    },
    "features": {
        response: "Our products have several great features! Would you like to see a demo?",
        options: []
    }
};

// Handle user input and manage the conversation flow
let currentNode = "greeting"; // Start with the greeting node

function showResponse(responseText, options = []) {
    const chatBox = document.getElementById("chat-box");
    chatBox.innerHTML += `<div class="bot-message">${responseText}</div>`;
    if (options.length > 0) {
        options.forEach(option => {
            chatBox.innerHTML += `<button class="chat-option" onclick="handleOption('${option.next}')">${option.text}</button>`;
        });
    }
    chatBox.scrollTop = chatBox.scrollHeight; // Scroll to the latest message
}

function handleOption(nextNode) {
    const node = decisionTree[nextNode];
    currentNode = nextNode;
    showResponse(node.response, node.options);
}

function handleUserMessage() {
    const userMessage = document.getElementById("user-message").value.trim();
    if (userMessage) {
        const chatBox = document.getElementById("chat-box");
        chatBox.innerHTML += `<div class="user-message">${userMessage}</div>`;
        document.getElementById("user-message").value = "";

        // Process the user's message and provide the appropriate response
        const node = decisionTree[currentNode];
        showResponse(node.response, node.options);
    }
}

document.getElementById("send-btn").addEventListener("click", handleUserMessage);

// Initially show the first response from the greeting node
showResponse(decisionTree.greeting.response, decisionTree.greeting.options);
