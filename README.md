





<html lang="en">
<head>
<meta charset="UTF-8">
<title>SLR Moderation Appeal</title>
<style>
    body {
        background: #0f0f0f;
        font-family: Arial, sans-serif;
        color: white;
        margin: 0;
        padding: 0;
    }
    .container {
        width: 50%;
        margin: auto;
        margin-top: 40px;
        background: #1a1a1a;
        padding: 25px;
        border-radius: 8px;
        border: 1px solid #333;
    }
    h2 {
        text-align: center;
        margin-bottom: 20px;
        font-weight: 600;
    }
    label {
        font-weight: 600;
        display: block;
        margin-top: 15px;
    }
    input, select, textarea {
        width: 100%;
        padding: 10px;
        margin-top: 6px;
        border-radius: 5px;
        border: none;
        background: #2a2a2a;
        color: white;
    }
    textarea {
        height: 120px;
        resize: none;
    }
    button {
        width: 100%;
        padding: 12px;
        margin-top: 20px;
        background: #0055ff;
        border: none;
        border-radius: 5px;
        color: white;
        font-size: 16px;
        font-weight: 600;
        cursor: pointer;
    }
    button:hover {
        background: #003fcc;
    }
</style>
</head>
<body>

<div class="container">
    <h2>SLR Moderation Appeal Form</h2>

    <form id="appealForm">
        
        <label>Type of Moderation Action</label>
        <select name="action" required>
            <option value="Mute">Mute</option>
            <option value="Timeout">Timeout</option>
            <option value="Kick">Kick</option>
            <option value="Soft Kick">Soft Kick</option>
            <option value="Warning">Warning</option>
            <option value="Ban">Ban</option>
            <option value="Soft Ban">Soft Ban</option>
        </select>

        <label>Roblox Username</label>
        <input type="text" name="roblox_user" required>

        <label>Roblox ID</label>
        <input type="text" name="roblox_id" required>

        <label>Discord Username</label>
        <input type="text" name="discord_user" required>

        <label>Discord ID</label>
        <input type="text" name="discord_id" required>

        <label>Case ID</label>
        <input type="text" name="case_id" required>

        <label>6‑Digit Reason Code</label>
        <input type="text" name="reason_code" maxlength="6" required>

        <label>Explain why you should be unpunished</label>
        <textarea name="appeal_reason" required></textarea>

        <button type="submit">Submit Appeal</button>
    </form>
</div>

<script>
document.getElementById("appealForm").addEventListener("submit", function(e) {
    e.preventDefault();

    const webhook = "https://discord.com/api/webhooks/1520990266339754146/cJjPciu4-OfEOhSMdOUXiUwU3MHJcj0b696UB3neHpjBdV8PxVbSXQVzvMFKEVYPysqv";

    const formData = new FormData(e.target);
    const appeal = {
        content: "New SLR Moderation Appeal Submitted:",
        embeds: [{
            title: "SLR Moderation Appeal",
            color: 3092790,
            fields: [
                { name: "Action Type", value: formData.get("action") },
                { name: "Roblox User", value: formData.get("roblox_user") },
                { name: "Roblox ID", value: formData.get("roblox_id") },
                { name: "Discord User", value: formData.get("discord_user") },
                { name: "Discord ID", value: formData.get("discord_id") },
                { name: "Case ID", value: formData.get("case_id") },
                { name: "Reason Code (6‑Digit)", value: formData.get("reason_code") },
                { name: "Appeal Reason", value: formData.get("appeal_reason") }
            ]
        }]
    };

    fetch(webhook, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(appeal)
    }).then(() => {
        alert("Your appeal has been submitted.");
        e.target.reset();
    }).catch(() => {
        alert("There was an error submitting your appeal.");
    });
});
</script>

</body>
</html>
