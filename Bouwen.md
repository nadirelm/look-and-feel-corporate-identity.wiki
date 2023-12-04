# Bouwen

Bij het bouwen heb ik over verschillende dingen nagedacht. Ik heb vooral nagedacht over hoe ik zo min mogelijk code schijf, maar alsnog wel alle functies erin zitten.

## Eerste stappen
Ik ben begonnen met het aanmaken van de hoofdpagina die ik index.html heb genoemd.
In de heading heb ik de volgende files gekoppeld. Stepsform.js en stepform.css. Dit zijn de files die ik nodig heb voor een werkende form met steps.

**code:**
`<head>
    <meta charset="UTF-8">
    <title>Title</title>
    <link href="resources/style/stepform.css" rel="stylesheet">
    <link href="https://maxcdn.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css" rel="stylesheet">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/2.1.3/jquery.min.js" ></script>
</head>
`
Vervolgens maak ik de stepform in html. Ik moet een profiel maken van de klant en begin in de form met bedrijfsinformatie. 

`<div class="form-wrap">
    <form id="SignupForm" action="">
        <fieldset>
            <legend> Bedrijfs informatie</legend>

            <div class="middle">
                <label>
                    <input type="radio" name="radio" checked/>
                    <div class="front-end box">
                        <span>Drive</span>
                        <h4>Vaker dan 80%</h4>
                    </div>
                </label>

                <label>
                    <input type="radio" name="radio"/>
                    <div class="back-end box">
                        <span>Public transport</span>
                        <h4>Vaker dan 80%</h4>
                    </div>
                </label>

                <label>
                    <input type="radio" name="radio"/>
                    <div class="back-end box">
                        <span>Walk</span>
                        <h4>Vaker dan 80%</h4>
                    </div>
                </label>

            </div>

            <label for="Bedrijfsnaam">Bedrijfsnaam</label>
            <input id="Bedrijfsnaam" type="text" />
            <label for="Email">Email</label>
            <input id="Email" type="text" />
            <label for="businessType">Bedrijfstype:</label>
            <select id="businessType" name="businessType">
                <option value="A">Winkel</option>
                <option value="B">Restaurant of voedselservice</option>
                <option value="C">Fitness- of wellnesscentrum</option>
                <option value="D">Autoreparatiebedrijf</option>
                <option value="E">Bouw- of verbouwingsbedrijf</option>
                <option value="F">Technologie- of elektronicawinkel</option>
                <option value="G">Outdoor avontuur of sportuitrusting</option>
                <option value="H">Boekwinkel of uitgeverij</option>
                <option value="I">Gezondheids- en wellnessdiensten (bijv. spa, salon)</option>
                <option value="J">Hobbywinkel of ambachtswinkel</option>
                <option value="K">Dierenwinkel of dierendiensten</option>
                <option value="L">Tuincentrum of kwekerij</option>
                <option value="M">Muziek- of entertainmentlocatie</option>
                <option value="N">Reisbureau of toerisme</option>
                <option value="O">Woninginrichting of keukenbenodigdheden</option>
                <option value="P">Gemeenschapsdienst of non-profitorganisatie</option>
                <option value="Anders">Anders (specificeer alstublieft)</option>
            </select>

            <label for="areaType">Bedrijfslocatie:</label>
            <select id="areaType" name="areaType">
                <option value="A">Stadsgebied</option>
                <option value="B">Voorstedelijk gebied</option>
                <option value="C">Landelijk gebied</option>
            </select>

            <label for="onlinePresence">Online Aanwezigheid</label>
            <select id="onlinePresence" name="onlinePresence">
                <option value="A">Ja, we hebben een sterke online aanwezigheid</option>
                <option value="B">Ja, maar het kan worden verbeterd</option>
                <option value="C">Nee, we hebben geen online aanwezigheid</option>
            </select>

            <label for="audience">Wie is uw voornaamste doelgroep?</label>
            <select id="audience" name="audience">
                <option value="A">Lokale bewoners</option>
                <option value="B">Toeristen of bezoekers</option>
                <option value="C">Een mix van beide</option>
            </select>

            <label for="sustainability">Geeft uw bedrijf prioriteit aan duurzaamheid?</label>
            <select id="sustainability" name="sustainability">
                <option value="A">Ja, we geven prioriteit aan duurzaamheid</option>
                <option value="B">We hebben enkele duurzaamheidsinitiatieven</option>
                <option value="C">Nee, duurzaamheid is geen focus</option>
            </select>

            <label for="communityInvolvement">Is uw bedrijf betrokken bij lokale evenementen en initiatieven?</label>
            <select id="communityInvolvement" name="communityInvolvement">
                <option value="A">Ja, we ondersteunen actief lokale evenementen en initiatieven</option>
                <option value="B">Af en toe nemen we deel aan gemeenschapsactiviteiten</option>
                <option value="C">Nee, we zijn niet betrokken bij de lokale gemeenschap</option>
            </select>


        </fieldset>

        <fieldset>
            <legend> Personeel</legend>
            <label for="employeeCount">Personeel:</label>
            <select id="employeeCount" name="employeeCount">
                <option value="A">1-5 werknemers</option>
                <option value="B">6-20 werknemers</option>
                <option value="C">21-50 werknemers</option>
                <option value="D">Meer dan 50 werknemers</option>
            </select>
        </fieldset>

        <fieldset>
            <legend> stapje 3</legend>

        </fieldset>

        <fieldset>
            <legend> Stapje 4</legend>

        </fieldset>

        <p>
            <input id="SaveAccount" type="button" value="Submit form" />
        </p>
    </form>
</div>
`
## Radiobuttons
Ik heb ook nagedacht over fancy radiobuttons. Ik gebruik radiobuttons omdat er maar 1 optie kan worden geselecteerd bij een multi choice vraag. Als de radiobutton wordt geselecteerd dan komt er een check tevoorschijn.

`            <div class="middle">
                <label>
                    <input type="radio" name="radio" checked/>
                    <div class="front-end box">
                        <span>Drive</span>
                        <h4>Vaker dan 80%</h4>
                    </div>
                </label>

                <label>
                    <input type="radio" name="radio"/>
                    <div class="back-end box">
                        <span>Public transport</span>
                        <h4>Vaker dan 80%</h4>
                    </div>
                </label>

                <label>
                    <input type="radio" name="radio"/>
                    <div class="back-end box">
                        <span>Walk</span>
                        <h4>Vaker dan 80%</h4>
                    </div>
                </label>

            </div>`
Met behulp van CSS kan ik het animeren. En vloeiend maken.

`.middle h1 {
    font-family: "Inter", sans-serif;
    color: var(--text);
}
.middle input[type=radio] {
    display: none;
}
.middle input[type=radio]:checked + .box {
    background-color: #000000;
    border-radius: 15px;
}
.middle input[type=radio]:checked + .box span {
    color: white;
    transform: translateY(20px);
}
.middle input[type=radio]:checked + .box span:before {
    transform: translateY(0px);
    opacity: 1;
}

.middle .box {
    width: 200px;
    height: 100px;
    background-color: #fff;
    transition: all 250ms ease;
    will-change: transition;
    display: inline-block;
    text-align: center;
    cursor: pointer;
    position: relative;
    font-family: "Inter", sans-serif;
    font-weight: 900;
}`

# CSS
Dit is mijn css voor de form.

`@import url('https://fonts.googleapis.com/css2?family=Rubik:wght@300;400&display=swap');
:root{
    --border: solid 1px #b2b3b5;
    --bg: #f6f6f6;
    --text: #000000;
}
body {
    font-family: 'Rubik', sans-serif;
    font-size: 13px;
    margin: 20px;
}
.form-wrap{
    width: 100%;
    margin: auto;
}
#main {
    width: 960px;
    margin: 0 auto;
    border: var(--border);
    -moz-border-radius: 10px;
    padding: 20px;
    border: var(--bg);
}
#header {
    text-align: center;
    border: var(--border);
    margin: 0 0 20px 0;
}
fieldset {
    border: none;
    max-width: 750px;
}
legend {
    font-size: 18px;
    margin: 0px;
    padding: 10px 0px;
    color: #000000;
    font-weight: bold;
}
label {
    width: 100%;
    display: block;
    margin: 15px 0 5px;
}
input[type="text"],
input[type="password"],select {
    outline: none;
    width: 100%;
    text-align: left;
    padding: 10px 10px;
    background-color: #ffffff;
    border-radius: 15px;
    text-decoration: none;
    color: var(--text);
    border: 2px solid black;
    transition: all 250ms ease;
    will-change: transition;
    font-size: 18px;
}
.prev,
.next, #SaveAccount {
    font-size: 18px;
    margin-top: 10px;
    display: block;
    width: 100%;
    text-align: center;
    padding: 10px 10px;
    background-color: #000000;
    border-radius: 15px;
    text-decoration: none;
    color: #ffffff;
    border: 2px solid black;
    transition: all 250ms ease;
    will-change: transition;
}
.prev:hover,
.next:hover {
    background-color: #000000;
    color: #ffffff;
    text-decoration: none;
}
.prev {
    float: left;
}
.next {
    float: left;
}
#steps {
    list-style: none;
    width: 100%;
    overflow: hidden;
    margin: 0px;
    padding: 0px;
}
#steps li {
    font-size: 24px;
    float: left;
    padding: 10px;
    color: #b0b1b3;
}
#steps li span {
    font-size: 11px;
    display: block;
}
#steps li.current {
    color: var(--text);
}
#makeWizard {
    background-color: #000000;
    color: #fff;
    padding: 5px 10px;
    text-decoration: none;
    font-size: 18px;
}
#makeWizard:hover {
    background-color: #000;
}


/*Optie knoppen*/

.middle {
    width: 100%;
    height: 140px;
    text-align: center;
}
.middle h1 {
    font-family: "Inter", sans-serif;
    color: var(--text);
}
.middle input[type=radio] {
    display: none;
}
.middle input[type=radio]:checked + .box {
    background-color: #000000;
    border-radius: 15px;
}
.middle input[type=radio]:checked + .box span {
    color: white;
    transform: translateY(20px);
}
.middle input[type=radio]:checked + .box span:before {
    transform: translateY(0px);
    opacity: 1;
}

.middle .box {
    width: 200px;
    height: 100px;
    background-color: #fff;
    transition: all 250ms ease;
    will-change: transition;
    display: inline-block;
    text-align: center;
    cursor: pointer;
    position: relative;
    font-family: "Inter", sans-serif;
    font-weight: 900;
}
.box{
    float: left;
    border: 2px solid black;
    border-radius: 15px;
    margin: 10px 10px 10px 0;
}

.middle .box:active {
    transform: translateY(5px);
}
.middle .box span {
    position: absolute;
    transform: translate(0, 0);
    left: 0;
    right: 0;
    transition: all 300ms ease;
    font-size: 1.5em;
    user-select: none;
    color: var(--text);
}
.middle .box span:before {
    font-size: 1.5em;
    font-family: FontAwesome;
    display: block;
    transform: translateY(-80px);
    opacity: 0;
    transition: all 300ms ease-in-out;
    font-weight: normal;
    color: white;
}
.middle .box h4{
    position: absolute;
    bottom: 0;
    width: 100%;
    text-align: center;
}
.middle .front-end span:before {
    content: '\f00c';
}
.middle .back-end span:before {
    content: "\f00c";
}
.middle p {
    color: #fff;
    font-family: "Inter", sans-serif;
    font-weight: 400;
}
.middle p a {
    text-decoration: underline;
    font-weight: bold;
    color: #fff;
}`

# Javascript
Deze code heb ik nodig zodat de form word verdeeld in stappen en de user stap voor stap de vragen kan invullen. De script valideerd ook gelijk de gegeven input, maar is niet noodzakelijk aangezien hij op de back-end nog eens word gevalideerd. De code werkt op basis van classes aan en uit zetten. En als de form is verzonden krijg je een bevestiging.

`var v = $("#booking-form").validate({
    rules: {
        bf_totalGuests: {
            required: true
        },
        bf_date: {
            required: true
        },
        bf_time: {
            required: true
        },
        bf_hours: {
            required: true
        },
        bf_fullname: {
            required: true
        },
        bf_email: {
            required: true,
            email: true
        }
    },
    errorElement: "span",
    errorClass: "error",
    errorPlacement: function (error, element) {
        error.insertBefore(element);
    }
});

$(".next-btn1").click(function () {
    if (v.form()) {
        $(".tab-pane").hide();
        $("#step2").fadeIn(1000);
        $(".progressbar-dots").removeClass("active");
        $(".progressbar-dots:nth-child(2)").addClass("active");
    }
});
$(".next-btn2").click(function () {
    if (v.form()) {
        $(".tab-pane").hide();
        $("#step3").fadeIn(1000);
        $(".progressbar-dots").removeClass("active");
        $(".progressbar-dots:nth-child(3)").addClass("active");
    }
});

$(".submit-btn").click(function () {
    if (v.form()) {
        $("#loader").show();
        setTimeout(function () {
            $("#booking-form").html(
                "<h2>Jouw formulier is verzonden</h2>"
            );
        }, 1000);
        return false;
    }
});
`
## Debug in browser
![](https://github.com/nadirelm/handprint-footprint/blob/main/wiki_img/form.png?raw=true)
