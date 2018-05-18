# Challenge 3 - Karrieresprung

## Story

Sie genießen Ihr neues, reiches Leben in vollen Zügen. Nichts in Ihrem Leben ist mehr so, wie es einmal war. Herrlich, denken Sie und greifen zur nächsten Bierdose, als es plötzlich an der Tür klingelt. Ein Mann mit einer Ihnen bekannten Stimme steht mit aufgeklappten Laptop vor der Tür. 

«Ich brauche Ihre Hilfe!», wendet er sich an Sie. Sie wollen schon die Tür schließen, doch plötzlich bemerken Sie, was er auf dem Bildschirm geöffnet hat: Den Beweis Ihres verbrecherischen Genies, den Beweis, dass Sie seinen Shop bestohlen haben. 

«Sie haben es also herausgefunden?», fragen Sie schließlich und lassen den verzweifelten Mann in Ihre Wohnung. 
«Ja», antwortet er Ihnen, während er eintritt und seinen Laptop auf Ihrem Küchentisch ablegt. 
«Also was sollen wir jetzt tun?», fragen Sie leicht hämisch grinsend. 

Der Mann erwidert: «Ich bin nicht hier um mit Ihnen über die Vergangenheit zu sprechen, ich weiß, daran kann man nichts ändern. Aber ich will Ihnen ein Angebot machen, von dem wir beide profitieren werden!» 

Unerwartet interessiert blicken Sie auf. «Ich möchte, dass Sie meinen neuen Contract überprüfen. Ich muss wissen, ob er noch Lücken hat. Aber ich weiß, Sie werden das nicht umsonst machen, also hier mein Angebot: Wenn Sie gute Arbeit leisten, dürfen Sie behalten, was Sie finden.» Er drückt Ihnen den Laptop in die Hand und Sie werfen einen Blick auf die Zeilen vor Ihnen. Auf den ersten Blick sieht alles nach einem standard ERC20 aus und Sie wollen Ihre Zeit nicht weiter damit verschwenden... doch dann fällt Ihnen etwas Ungewöhnliches auf und Sie beginnen laut zu lachen. 

«Ich darf also alles behalten, was ich finde?» Der Mann nickt eifrig. 
«Gut. Ich mache es.» 

Und Runde 3 beginnt.

## Source Code (gekürzt)

```javascript
// ----------------------------------------------------------------------------
// ERC Token Standard #20 Interface
// https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20-token-standard.md
// ----------------------------------------------------------------------------
contract ERC20Interface {
    function totalSupply() public constant returns (uint);
    function balanceOf(address tokenOwner) public constant returns (uint balance);
    function allowance(address tokenOwner, address spender) public constant returns (uint remaining);
    function transfer(address to, uint tokens) public returns (bool success);
    function approve(address spender, uint tokens) public returns (bool success);
    function transferFrom(address from, address to, uint tokens) public returns (bool success);

    event Transfer(address indexed from, address indexed to, uint tokens);
    event Approval(address indexed tokenOwner, address indexed spender, uint tokens);
}

// ----------------------------------------------------------------------------
// Revolutionary ERC20 for "Stimmungsrocker" beer investments
// ----------------------------------------------------------------------------
contract StimmungsrockerToken is ERC20Interface {
    string public symbol;
    string public  name;
    uint public totalSupplyField;
    uint public price;
    address public ceo;

    modifier onlyCeo(){
        require(msg.sender == ceo);
        _;
    }

    mapping(address => uint) balances;
    mapping(address => mapping(address => uint)) allowed;

    constructor(uint _totalSupply, uint _price) public {
        ceo = msg.sender;
        name = "Stimmungsrockeranteile";
        symbol = "SRocker";
        price = _price;
        totalSupplyField = _totalSupply;
        balances[this] = totalSupplyField;
        emit Transfer(address(0), this, totalSupplyField);
    }

    function totalSupply() public constant returns (uint) {
        return totalSupplyField - balances[address(0)];
    }

    function balanceOf(address tokenOwner) public constant returns (uint balance) {
        return balances[tokenOwner];
    }

    function allowance(address tokenOwner, address spender) public constant returns (uint remaining) {
        return allowed[tokenOwner][spender];
    }

    function transfer(address to, uint tokens) public returns (bool success) {
        require(balances[msg.sender] > 0);
        require(tokens > 0);
        require(balances[msg.sender] - tokens >= 0);
        balances[msg.sender] = balances[msg.sender] - tokens;
        balances[to] = balances[to] + tokens;
        emit Transfer(msg.sender, to, tokens);
        return true;
    }

    function approve(address spender, uint tokens) public returns (bool success) {
        // The UI guys should care about: https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20-token-standard.md
        allowed[msg.sender][spender] = tokens;
        emit Approval(msg.sender, spender, tokens);
        return true;
    }

    function transferFrom(address from, address to, uint tokens) public returns (bool success) {
        require(balances[from] >= tokens);
        require(allowed[from][msg.sender] >= tokens);
        balances[from] = balances[from] - tokens;
        allowed[from][msg.sender] = allowed[from][msg.sender] - tokens;
        balances[to] = balances[to] + tokens;
        emit Transfer(from, to, tokens);
        return true;
    }

    function setPrice(uint256 _price) public onlyCeo payable {
        require (_price != 0);
        uint oldPrice = price;
        price = _price;

        uint distributedTokens = totalSupply() - balances[this];

        if (oldPrice < price){
            require(msg.value == distributedTokens * (price - oldPrice));
            return;
        }
        require (msg.value == 0);
        if (oldPrice > price)
            msg.sender.transfer(distributedTokens * (oldPrice - price));
    }

    function buy() external payable{
        require(msg.value != 0);
        require(msg.value % price == 0);

        uint amount = msg.value / price;
        require(balances[this] >= amount);
        balances[msg.sender] += amount;
        balances[this] -= amount;
        emit Transfer(this, msg.sender, amount);
    }

    function sell(uint amount) external{
        require(balances[msg.sender] >= amount);
        balances[this] += amount;
        balances[msg.sender] -= amount;
        uint revenue = amount * price;
        msg.sender.transfer(revenue);
        emit Transfer(msg.sender, this, amount);
    }
}
```