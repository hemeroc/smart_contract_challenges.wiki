# Challenge 2 - Am nächsten Morgen

## Story

Selbstbewussten Schrittes verlassen Sie am nächsten Morgen ihr Büro, so früh wie noch nie zuvor. Gekündigt! Sie grinsen bis über beide Ohren. Zuhause angekommen ist es klar: Das muss gefeiert werden. Doch wer so viel Geld hat muss das Haus erst gar nicht verlassen, um zu feiern. Eine Minute später haben Sie die Website Ihrer Lieblings-Brauerei offen, und kaufen so viel Bier wie Sie können. 

Nachdem Sie ein paar Einladungen verschickt haben merken Sie, dass von Ihrem vielen Geld kaum etwas übrig ist. Mit großem Entsetzen rufen Sie die Brauerei an und bitten um eine Stornierung. Nachdem Sie Ihre Situation geschildert haben antwortet Ihnen die gelassene und ruhige Callcenter-Stimme: "Da sind uns leider wirklich die Hände gebunden, wir empfehlen Ihnen aber gerne unser neues Produkt den "Stimmungsrocker"! Ein Bier das Sie wieder zur Laune bringt!" 

Sprachlos legen Sie auf und machen sich an die Arbeit: "Runde zwei."

## Source Code (gekürzt)

```javascript
contract EasyBillBrewery {
    uint public retailPrice;
    uint public inventoryCount;
    address public ceo;
    mapping(uint8 => uint) public inventory;
    mapping(uint8 => uint) public prices;
    mapping(address => bytes32) public toAddresses;

    modifier for_ceo(){
        require(msg.sender == ceo);
        _;
    }

    // constructor 
    function EasyBill8rewery(uint _retailPrice) public {
        assert(inventoryCount == 0);
        ceo = msg.sender;
        retailPrice = _retailPrice;
    }

    // ceo can take all the money
    function payout() public for_ceo {
        ceo.transfer(address(this).balance);
    }

    // customer can buy some article
    function buy(uint8 _article, uint8 _amount) public payable {
        require(toAddresses[msg.sender][0] != 0);
        require(_amount > 0);
        require(inventory[_article] >= _amount);
        require(msg.value == prices[_article] * _amount);

        inventory[_article] -= _amount;
        inventoryCount -= _amount;
    }

    // sets the shipping address of the curstomer
    function setShippingAddress(bytes32 _toAddress) public {
        require(_toAddress[0] != 0);
        toAddresses[msg.sender] = _toAddress;
    }

    function setArticelAmount(uint8 _article, uint8 _amount) public for_ceo {
        require(_amount != inventory[_article]);

        if (_amount < inventory[_article])
            inventoryCount -= (inventory[_article] - _amount);
        else if (_amount > inventory[_article])
            inventoryCount += _amount - inventory[_article];

        inventory[_article] = _amount;
    }

    function setArticelPrice(uint8 _article, uint _price) public for_ceo {
        require(inventory[_article] == 0 || _price > 0);
        prices[_article] = _price;
    }

    function setRetailPrice(uint _retailPrice) public for_ceo {
        retailPrice = _retailPrice;
    }

    // if someone has enough money, he or she can buy the whole company
    function buyTheWholeCompany(uint _newRetailPrice) public payable {
        require(msg.value >= retailPrice);
        retailPrice = _newRetailPrice;

        address oldCeo = ceo;
        ceo = msg.sender;

        oldCeo.transfer(msg.value);
    }
}
```