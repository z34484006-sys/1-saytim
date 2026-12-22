const registerForm = document.getElementById("registerForm");

const register = document.getElementById("register");
const website = document.getElementById("website");

let customer = JSON.parse(localStorage.getItem("customer"));

function openWebsite() {
    register.hidden = true;
    website.hidden = false;
}

if (customer) {
    openWebsite();
}

registerForm.addEventListener("submit", function(e) {
    e.preventDefault();

    customer = {
        name: document.getElementById("name").value.trim(),
        phone: document.getElementById("phone").value.trim(),
        telegram: document.getElementById("telegram").value.trim()
    };

    if (!customer.name || !customer.phone || !customer.telegram) {
        alert("Barcha maydonlarni to‘ldiring!");
        return;
    }

    localStorage.setItem("customer", JSON.stringify(customer));

    openWebsite();

    alert("Xush kelibsiz, " + customer.name + "!");
});

function order(service) {
    document.getElementById("orderText").value = service;

    document.getElementById("orders").scrollIntoView({
        behavior: "smooth"
    });
}

function sendOrder() {
    let text = document.getElementById("orderText").value.trim();

    if (!text) {
        alert("Buyurtmangizni yozing!");
        return;
    }

    let message =
        "YANGI BUYURTMA!\n\n" +
        "Ism: " + customer.name + "\n" +
        "Telefon: " + customer.phone + "\n" +
        "Telegram: " + customer.telegram + "\n" +
        "Buyurtma: " + text;

    let url = "https://t.me/Ayyubxonman?text=" +
        encodeURIComponent(message);

    window.open(url, "_blank");
}

function askAI() {
    let question = document.getElementById("question").value
        .trim().toLowerCase();

    let chat = document.getElementById("chat");

    if (!question) return;

    let answer = "Savolingiz uchun rahmat! Buyurtma berish uchun xizmatlar bo‘limini ko‘ring.";

    if (question.includes("narx")) {
        answer = "Xizmatlar narxi buyurtma turiga qarab kelishiladi.";
    }

    else if (question.includes("sayt")) {
        answer = "Biz biznes saytlari, internet do‘konlar va boshqa saytlar yaratamiz.";
    }

    else if (question.includes("salom")) {
        answer = "Assalomu alaykum! Ayub Web Studio xizmatlariga xush kelibsiz!";
    }

    else if (question.includes("telegram")) {
        answer = "Biz bilan @Ayyubxonman orqali bog‘lanishingiz mumkin.";
    }

    chat.innerHTML += "<br><br><b>Siz:</b> " +
        question +
        "<br><b>AI:</b> " + answer;

    document.getElementById("question").value = "";
    chat.scrollTop = chat.scrollHeight;
}
