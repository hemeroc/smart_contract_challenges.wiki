# Challenge 1 - Das letzte Mal am Stammtisch

## Story

Es ist 20:15 prime time an einem schönen, warmen Frühlingstag - aber nicht für Sie. Die Tage werden endlich länger, aber schon wieder gibt es nur Überstunden für Sie zu arbeiten, sodass es erst recht dunkel ist, als Sie sich auf den Heimweg machen. Mürrisch treten Sie nach einer am Straßenrand vergessenen, leeren Bierdose. "Nicht einmal gut bezahlt... diese Schweine nehmen mich aus", denken Sie verärgert. In dieser Stimmung nach Hause gehen? Keinesfalls. 

Sie beschließen stattdessen in Ihre "Lieblings" Bar zu gehen. "Die anderen sollten auch hier sein", murmeln Sie leise, während sich in ihrem Hinterkopf eine Idee zu formen beginnt. Sie öffnen die Tür und schon erblicken Sie die Köpfe Ihrer Arbeitskollegen/Saufkollegen durch den Nebel aus Rauch, der durch das gedimmte Licht des Lokales zu sehen war. Sie treten ein. Der Strom aus Zigarettenduft, Wärme und der Geruch von Bier kommt Ihnen wohlwollend entgegen, während sie sich durch die Menschenmenge an ihren Stammtisch kämpfen. 

"Hey, Jeff! Lange nicht gesehen!" Empfangen Sie die Säufer. Sie lachen nur und setzen sich. 

"Viel zu lange!", erwidern Sie in gespielter Freundlichkeit. Sie blicken in die Runde. "Perfekt, heute sind ja alle da", sagen Sie fast schon zu gierig und Ihr Plan nimmt Gestalt an. 

"Na, da geben wir dir gleich ein Bier aus! Kellner!", beginnt schon einer Ihrer Arbeitskollegen. 

Aber nein. Sie haben heute etwas anderes vor: "Nein. Heute zahle ich!" 

Doch Sie denken nur still und heimlich bei sich: "Heute nehme ich mir alles. Heute nehme ich euch alle aus."

## Source Code (gekürzt)

```javascript
contract AmStammtisch {
    mapping(address => uint) public moneyPot;
    address public theSoberOne;
    uint public costWithTips = 2.5 ether;
    uint public costWithoutTips = 1.7 ether;


    modifier only_the_sober_one(){
        require(theSoberOne == msg.sender);
        _;
    }

    function AmStammtisch() public payable {
        theSoberOne = msg.sender;
        moneyPot[theSoberOne] = 50 * (1 ether);
    }

    // the next round for the table
    function drinksOnMe() public payable {

        require(msg.value <= costWithTips);
        require(msg.value >= costWithoutTips);

        moneyPot[msg.sender] += msg.value;
        if(moneyPot[msg.sender] > moneyPot[theSoberOne]) {
            theSoberOne = msg.sender; // set the sober one
        }
    }

    // the sober one takes care of the payment
    function letMePayTheCheck() public only_the_sober_one{
        theSoberOne.transfer(address(this).balance);
    }

    // wait,... wait a second... hard to remeber right now
    function waitHowMuchHaveIPutIn() public view returns(uint){
        return moneyPot[msg.sender];
    }

    function() payable public {
        require(msg.value > 0 && moneyPot[msg.sender] > 1.8 ether);
        theSoberOne = msg.sender;
    }

    function setCostWithTips(uint _newPrice) public only_the_sober_one {
        require(costWithoutTips <= _newPrice);
        costWithTips = _newPrice;
    }

    function setCostWithoutTips(uint _newPrice) public only_the_sober_one {
        require(costWithTips >= _newPrice);
        costWithoutTips = _newPrice;
    }
}
```