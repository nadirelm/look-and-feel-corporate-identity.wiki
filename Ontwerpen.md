# Ontwerp fase
Ik heb een aantal schetsen gemaakt en designs op de computer.
Schetsen:
![](https://github.com/nadirelm/look-and-feel-corporate-identity/blob/main/WhatsApp%20Image%202023-11-06%20at%2018.27.32.jpeg?raw=true)

![](https://github.com/nadirelm/look-and-feel-corporate-identity/blob/main/WhatsApp%20Image%202023-11-06%20at%2018.27.33.jpeg?raw=true)

# Code
## Html
Ik probeer de form zo netjes mogelijk op te bouwen. Daarbij gebruik ik labels en geef ik ze nette namen.
Hier een aantal voorbeelden:

**Radiobuttons**
`<label>
   <input type="radio" name="radio"/>
     <div class="back-end box">
        <span>Public transport</span>
         <span>Vaker dan 80%</span>
         </div>
 </label>`


**Optionbuttons**
`<label for="areaType">Bedrijfslocatie:</label>
            <select id="areaType" name="areaType">
                <option value="A">Stadsgebied</option>
                <option value="B">Voorstedelijk gebied</option>
                <option value="C">Landelijk gebied</option>
            </select>`

**Selectbutton**
`        <fieldset>
            <legend> Personeel</legend>
            <label for="employeeCount">Personeel:</label>
            <select id="employeeCount" name="employeeCount">
                <option value="A">1-5 werknemers</option>
                <option value="B">6-20 werknemers</option>
                <option value="C">21-50 werknemers</option>
                <option value="D">Meer dan 50 werknemers</option>
            </select>
        </fieldset>`