# Challenge 4 - Hochhinaus

## Story

Ein Leben voller Reichtum ist traumhauft - wird jedenfalls behauptet und Sie können nicht abstreiten, dass es den ein oder anderen Vorzug sehr wohl gab. Dennoch, tief in Ihrem Inneren spüren Sie es schon, das Verlangen nach mehr. Mehr Abenteuer, mehr Aufregung, mehr Herausforderungen. 

Sie liegen, wie zu Ihrem gewohnten Tagesablauf geworden, auf der Couch mit einem Bier in der Hand, als sie eine Mail am Smartphone erhalten: 

«Sicherheitsexperte auf dem Gebiet Block-Chains gesucht! Die Challenge ist seit heute 19:00 in der Chain verfügbar. Wer sie als erstes knackt, bekommt den Job.» 

Arbeiten? Tz. Sie lächeln in dem Gedanken, dass Sie das nicht mehr müssen. Reine Neugier, sagen Sie sich, mehr nicht, nur mal schauen, als Sie Sonntag 09:59 am Pc sitzen. Der Sekunden-Zeiger überschreitet die Markierung und blitzschnell aktualisieren Sie. Ihre Augen mustern begierg den Code: diesmal ist es schwieriger. Ein Grinsen breitet sich auf Ihrem Mund aus und Sie murmeln unbewusst: «Challange Accepeted.» 

Runde 4 beginnt.

## Source Code (gekürzt)

```javascript
contract HopAndMaltOracle{
    // Contract oracle
    address public oracle;

    modifier onlyOracle(){
        require(msg.sender == oracle);
        _;
    }
    uint public maltMarketCap;
    uint public hopMarketCap;

    // Callback function
    event MaltMarketCapChanged();
    event HopMarketCapChanged();

    constructor(uint _maltCap, uint _hopCap) public payable {
        oracle = msg.sender;
        maltMarketCap = _maltCap;
        hopMarketCap = _hopCap;
        emit MaltMarketCapChanged();
        emit HopMarketCapChanged();
    }

    function updateMaltMarketCap(uint _cap) public onlyOracle {
        maltMarketCap = _cap;
        emit MaltMarketCapChanged();
    }

    function updateHopMarketCap(uint _cap) public onlyOracle {
        hopMarketCap = _cap;
        emit HopMarketCapChanged();
    }

    function IDidIt() public{
        require(address(this).balance % 2 == 1);
        msg.sender.transfer(address(this).balance);
    }
}

```