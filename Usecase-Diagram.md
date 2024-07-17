<h2>Usecase Diagram</h2>
유스케이스 다이어그램(Usecase Diagram)은 시스템이 제공하는 기능과 그 기능을 사용하는 행위자(Actor)들 간의 관계를 시각적으로 표현한 다이어그램입니다.<br>
이를 통해 시스템의 요구사항을 정의하고, 시스템의 범위를 이해하는 데 도움을 줍니다.<br>
<br>
<h2>Usecase Diagram의 구성요소</h2>
        <h3>1. 행위자(Actor)</h3>
        <p><strong>정의:</strong> 시스템 외부에서 시스템과 상호작용하는 사람이나 다른 시스템을 의미합니다.</p>
        <p><strong>표현:</strong> 막대형 인간 아이콘으로 표현되며, 시스템과 상호작용하는 주체입니다.</p>
        <div class="subsection">
            <h3>종류:</h3>
            <ul>
                <li><strong>기본 행위자(Primary Actor):</strong> 시스템을 직접 사용하여 이익을 얻는 사용자입니다.</li>
                <li><strong>보조 행위자(Secondary Actor):</strong> 시스템을 직접 사용하지 않지만 시스템의 동작에 필요한 외부 시스템이나 사용자입니다.</li>
            </ul>
        </div>
        <br>
        <h3>2. 유스케이스(Usecase)</h3>
        <p><strong>정의:</strong> 시스템이 제공하는 기능이나 서비스를 의미합니다. 사용자에게 가치를 제공하는 시스템의 행동을 설명합니다.</p>
        <p><strong>표현:</strong> 타원형으로 표현되며, 행위자가 수행하는 기능을 나타냅니다.</p>
        <br>
        <h3>3. 시스템 경계(System Boundary)</h3>
        <p><strong>정의:</strong> 시스템의 범위를 나타내는 경계로, 시스템이 제공하는 모든 유스케이스를 포함합니다.</p>
        <p><strong>표현:</strong> 직사각형으로 표현되며, 이 직사각형 안에 시스템의 유스케이스들이 배치됩니다.</p>
        <br>
        <h3>4. 관계(Relationship)</h3>
        <p><strong>정의:</strong> 행위자와 유스케이스 간, 또는 유스케이스와 유스케이스 간의 상호작용을 나타냅니다.</p>
        <p><strong>표현:</strong> 실선, 점선 등 다양한 형태로 표현됩니다.</p>
        <div class="subsection">
            <h3>종류:</h3>
            <ul>
                <li><strong>연관(Association):</strong> 행위자와 유스케이스 간의 기본적인 관계를 나타내며, 실선으로 표현됩니다.</li>
                <li><strong>포함(Include):</strong> 한 유스케이스가 다른 유스케이스를 반드시 포함해야 할 때 사용되며, 점선 화살표로 표현됩니다.</li>
                <li><strong>확장(Extend):</strong> 기본 유스케이스의 기능을 확장할 때 사용되며, 점선 화살표로 표현됩니다.</li>
                <li><strong>일반화(Generalization):</strong> 유스케이스나 행위자 간의 상속 관계를 나타내며, 삼각형 화살표로 표현됩니다.</li>
            </ul>
        </div>
        <br>
<h2>Usecase Diagram의 구성요소</h2>