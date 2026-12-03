
<?php
$message = "";

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $name = trim($_POST["name"] ?? "");
    $email = trim($_POST["email"] ?? "");

    if ($name !== "" && filter_var($email, FILTER_VALIDATE_EMAIL)) {
        // Process the form here, e.g. save to a database.
        $message = "Form submitted successfully!";
    } else {
        $message = "Please enter a name and valid email.";
    }
}
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Popup Form</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <button type="button" id="openPopup">
        Open form
    </button>

    <?php if ($message !== ""): ?>
        <p><?= htmlspecialchars($message, ENT_QUOTES, 'UTF-8') ?></p>
    <?php endif; ?>

    <div class="modal" id="popup" aria-hidden="true">
        <div class="modal-content"
             role="dialog"
             aria-modal="true"
             aria-labelledby="popupTitle">

            <button type="button" class="close"
                    id="closePopup" aria-label="Close popup">
                &times;
            </button>

            <h2 id="popupTitle">Contact us</h2>

            <form method="POST" action="">
                <label for="name">Your name</label>
                <input type="text" id="name" name="name"
                       autocomplete="name" required>

                <label for="email">Your email</label>
                <input type="email" id="email" name="email"
                       autocomplete="email" required>

                <button type="submit">Submit</button>
            </form>
        </div>
    </div>

    <script>
        const popup = document.getElementById("popup");
        const openButton = document.getElementById("openPopup");
        const closeButton = document.getElementById("closePopup");

        function openPopup() {
            popup.classList.add("active");
            popup.setAttribute("aria-hidden", "false");
            document.body.classList.add("modal-open");
            document.getElementById("name").focus();
        }

        function closePopup() {
            popup.classList.remove("active");
            popup.setAttribute("aria-hidden", "true");
            document.body.classList.remove("modal-open");
            openButton.focus();
        }

        openButton.addEventListener("click", openPopup);
        closeButton.addEventListener("click", closePopup);

        popup.addEventListener("click", function (event) {
            if (event.target === popup) closePopup();
        });

        document.addEventListener("keydown", function (event) {
            if (event.key === "Escape" &&
                popup.classList.contains("active")) {
                closePopup();
            }
        });

        <?php if ($_SERVER["REQUEST_METHOD"] === "POST"): ?>
            openPopup();
        <?php endif; ?>
    </script>

</body>
</html>
