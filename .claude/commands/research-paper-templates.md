# Research Paper Templates - Draw.io & HTML Templates

このファイルはresearch-paperスキルで使用するテンプレートのリファレンスです。

## Draw.io XML テンプレート集

### Template 1: 論文章構造図（縦フロー）

```xml
<mxfile host="app.diagrams.net" version="21.0.0">
  <diagram id="paper-flow" name="論文章構造">
    <mxGraphModel dx="1200" dy="800" grid="1" gridSize="10" guides="1" page="1" pageWidth="1169" pageHeight="827">
      <root>
        <mxCell id="0"/><mxCell id="1" parent="0"/>
        
        <!-- RQ Box -->
        <mxCell id="10" value="&lt;b&gt;Research Question&lt;/b&gt;" 
          style="ellipse;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;fontSize=13;fontStyle=1;" 
          vertex="1" parent="1">
          <mxGeometry x="360" y="30" width="280" height="60" as="geometry"/>
        </mxCell>
        
        <!-- Chapter 1: Introduction -->
        <mxCell id="11" value="&lt;b&gt;第1章: 序論&lt;/b&gt;&#xa;研究背景・目的・問い" 
          style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;fontSize=11;" 
          vertex="1" parent="1">
          <mxGeometry x="360" y="130" width="280" height="60" as="geometry"/>
        </mxCell>
        
        <!-- Arrow: RQ → Ch1 -->
        <mxCell id="a1" edge="1" source="10" target="11" parent="1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        
        <!-- Chapter 2: Literature Review -->
        <mxCell id="12" value="&lt;b&gt;第2章: 先行研究レビュー&lt;/b&gt;&#xa;理論的枠組み・研究ギャップ" 
          style="rounded=1;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;fontSize=11;" 
          vertex="1" parent="1">
          <mxGeometry x="360" y="230" width="280" height="60" as="geometry"/>
        </mxCell>
        <mxCell id="a2" edge="1" source="11" target="12" parent="1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        
        <!-- Chapter 3: Methodology -->
        <mxCell id="13" value="&lt;b&gt;第3章: 研究方法&lt;/b&gt;&#xa;研究デザイン・データ収集・分析" 
          style="rounded=1;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;fontSize=11;" 
          vertex="1" parent="1">
          <mxGeometry x="360" y="330" width="280" height="60" as="geometry"/>
        </mxCell>
        <mxCell id="a3" edge="1" source="12" target="13" parent="1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        
        <!-- Chapter 4: Results -->
        <mxCell id="14" value="&lt;b&gt;第4章: 結果&lt;/b&gt;&#xa;分析結果・発見事項" 
          style="rounded=1;whiteSpace=wrap;html=1;fillColor=#ffe6cc;strokeColor=#d79b00;fontSize=11;" 
          vertex="1" parent="1">
          <mxGeometry x="360" y="430" width="280" height="60" as="geometry"/>
        </mxCell>
        <mxCell id="a4" edge="1" source="13" target="14" parent="1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        
        <!-- Chapter 5: Discussion -->
        <mxCell id="15" value="&lt;b&gt;第5章: 考察&lt;/b&gt;&#xa;解釈・理論的含意・実務的示唆" 
          style="rounded=1;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#b85450;fontSize=11;" 
          vertex="1" parent="1">
          <mxGeometry x="360" y="530" width="280" height="60" as="geometry"/>
        </mxCell>
        <mxCell id="a5" edge="1" source="14" target="15" parent="1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        
        <!-- Chapter 6: Conclusion -->
        <mxCell id="16" value="&lt;b&gt;第6章: 結論&lt;/b&gt;&#xa;まとめ・限界・今後の課題" 
          style="rounded=1;whiteSpace=wrap;html=1;fillColor=#e1d5e7;strokeColor=#9673a6;fontSize=11;" 
          vertex="1" parent="1">
          <mxGeometry x="360" y="630" width="280" height="60" as="geometry"/>
        </mxCell>
        <mxCell id="a6" edge="1" source="15" target="16" parent="1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        
        <!-- Contribution Box -->
        <mxCell id="17" value="&lt;b&gt;研究貢献&lt;/b&gt;&#xa;理論的貢献 / 実務的含意" 
          style="ellipse;whiteSpace=wrap;html=1;fillColor=#f0f0f0;strokeColor=#666;fontSize=11;fontStyle=1;" 
          vertex="1" parent="1">
          <mxGeometry x="360" y="730" width="280" height="60" as="geometry"/>
        </mxCell>
        <mxCell id="a7" edge="1" source="16" target="17" parent="1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

### Template 2: 概念モデル図（変数間関係）

```xml
<mxfile host="app.diagrams.net" version="21.0.0">
  <diagram id="concept-model" name="概念モデル">
    <mxGraphModel dx="1200" dy="800" grid="1" gridSize="10" guides="1" page="1" pageWidth="1169" pageHeight="827">
      <root>
        <mxCell id="0"/><mxCell id="1" parent="0"/>
        
        <!-- Independent Variable -->
        <mxCell id="10" value="&lt;b&gt;独立変数&lt;/b&gt;&#xa;(Independent Variable)&#xa;&#xa;X1: 要因1&#xa;X2: 要因2&#xa;X3: 要因3" 
          style="rounded=1;whiteSpace=wrap;html=1;fillColor=#dae8fc;strokeColor=#6c8ebf;fontSize=11;verticalAlign=middle;" 
          vertex="1" parent="1">
          <mxGeometry x="80" y="300" width="200" height="130" as="geometry"/>
        </mxCell>
        
        <!-- Mediating Variable -->
        <mxCell id="11" value="&lt;b&gt;媒介変数&lt;/b&gt;&#xa;(Mediating Variable)&#xa;&#xa;M: 媒介要因" 
          style="rounded=1;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#d6b656;fontSize=11;verticalAlign=middle;" 
          vertex="1" parent="1">
          <mxGeometry x="440" y="330" width="180" height="80" as="geometry"/>
        </mxCell>
        
        <!-- Dependent Variable -->
        <mxCell id="12" value="&lt;b&gt;従属変数&lt;/b&gt;&#xa;(Dependent Variable)&#xa;&#xa;Y: 結果変数" 
          style="rounded=1;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#82b366;fontSize=11;verticalAlign=middle;" 
          vertex="1" parent="1">
          <mxGeometry x="800" y="300" width="200" height="130" as="geometry"/>
        </mxCell>
        
        <!-- Moderating Variable -->
        <mxCell id="13" value="&lt;b&gt;調整変数&lt;/b&gt;&#xa;(Moderating Variable)&#xa;Z: 調整要因" 
          style="rhombus;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#b85450;fontSize=10;verticalAlign=middle;" 
          vertex="1" parent="1">
          <mxGeometry x="420" y="160" width="220" height="100" as="geometry"/>
        </mxCell>
        
        <!-- Arrows -->
        <mxCell id="a1" value="H1: +" edge="1" source="10" target="11" parent="1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="a2" value="H2: +" edge="1" source="11" target="12" parent="1">
          <mxGeometry relative="1" as="geometry"/>
        </mxCell>
        <mxCell id="a3" value="H3: +" edge="1" source="10" target="12" parent="1">
          <mxGeometry relative="1" as="geometry">
            <Array as="points">
              <mxPoint x="200" y="500"/>
              <mxPoint x="880" y="500"/>
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="a4" value="H4: 調整効果" edge="1" source="13" target="a1" parent="1">
          <mxGeometry relative="0.5" as="geometry"/>
        </mxCell>
        
        <!-- Legend -->
        <mxCell id="20" value="凡例&#xa;→ 正の影響（＋）&#xa;H1〜H4: 仮説番号" 
          style="text;html=1;strokeColor=none;fillColor=none;align=left;verticalAlign=top;fontSize=10;fontColor=#666;" 
          vertex="1" parent="1">
          <mxGeometry x="80" y="550" width="200" height="80" as="geometry"/>
        </mxCell>
        
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

### Template 3: 研究方法比較マトリクス

```xml
<mxfile host="app.diagrams.net" version="21.0.0">
  <diagram id="method-matrix" name="研究方法比較">
    <mxGraphModel dx="1400" dy="900" grid="1" gridSize="10" guides="1" page="1" pageWidth="1654" pageHeight="1169">
      <root>
        <mxCell id="0"/><mxCell id="1" parent="0"/>
        
        <!-- Title -->
        <mxCell id="100" value="&lt;b&gt;研究方法 比較マトリクス&lt;/b&gt;" 
          style="text;html=1;strokeColor=none;fillColor=none;align=center;verticalAlign=top;fontSize=16;fontStyle=1;" 
          vertex="1" parent="1">
          <mxGeometry x="200" y="20" width="900" height="40" as="geometry"/>
        </mxCell>
        
        <!-- Header Row -->
        <mxCell id="10" value="評価項目" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#003399;fontColor=#ffffff;strokeColor=#003399;fontStyle=1;fontSize=11;" vertex="1" parent="1"><mxGeometry x="40" y="70" width="160" height="50" as="geometry"/></mxCell>
        <mxCell id="11" value="方法A&#xa;(定量サーベイ)" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#003399;fontColor=#ffffff;strokeColor=#003399;fontStyle=1;fontSize=11;" vertex="1" parent="1"><mxGeometry x="200" y="70" width="200" height="50" as="geometry"/></mxCell>
        <mxCell id="12" value="方法B&#xa;(定性インタビュー)" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#003399;fontColor=#ffffff;strokeColor=#003399;fontStyle=1;fontSize=11;" vertex="1" parent="1"><mxGeometry x="400" y="70" width="200" height="50" as="geometry"/></mxCell>
        <mxCell id="13" value="方法C&#xa;(混合研究法)" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#003399;fontColor=#ffffff;strokeColor=#003399;fontStyle=1;fontSize=11;" vertex="1" parent="1"><mxGeometry x="600" y="70" width="200" height="50" as="geometry"/></mxCell>
        <mxCell id="14" value="方法D&#xa;(事例研究)" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#003399;fontColor=#ffffff;strokeColor=#003399;fontStyle=1;fontSize=11;" vertex="1" parent="1"><mxGeometry x="800" y="70" width="200" height="50" as="geometry"/></mxCell>
        
        <!-- Data rows -->
        <mxCell id="20" value="実施コスト" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#ccc;fontSize=11;" vertex="1" parent="1"><mxGeometry x="40" y="120" width="160" height="50" as="geometry"/></mxCell>
        <mxCell id="21" value="中" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#ccc;fontSize=11;" vertex="1" parent="1"><mxGeometry x="200" y="120" width="200" height="50" as="geometry"/></mxCell>
        <mxCell id="22" value="低" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#ccc;fontSize=11;" vertex="1" parent="1"><mxGeometry x="400" y="120" width="200" height="50" as="geometry"/></mxCell>
        <mxCell id="23" value="高" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f8cecc;strokeColor=#ccc;fontSize=11;" vertex="1" parent="1"><mxGeometry x="600" y="120" width="200" height="50" as="geometry"/></mxCell>
        <mxCell id="24" value="中〜高" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#ccc;fontSize=11;" vertex="1" parent="1"><mxGeometry x="800" y="120" width="200" height="50" as="geometry"/></mxCell>
        
        <!-- More rows... -->
        <mxCell id="30" value="査読評価" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#f5f5f5;strokeColor=#ccc;fontSize=11;" vertex="1" parent="1"><mxGeometry x="40" y="170" width="160" height="50" as="geometry"/></mxCell>
        <mxCell id="31" value="高（一般化可）" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#ccc;fontSize=11;" vertex="1" parent="1"><mxGeometry x="200" y="170" width="200" height="50" as="geometry"/></mxCell>
        <mxCell id="32" value="中（深い洞察）" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#ccc;fontSize=11;" vertex="1" parent="1"><mxGeometry x="400" y="170" width="200" height="50" as="geometry"/></mxCell>
        <mxCell id="33" value="高（総合的）" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#d5e8d4;strokeColor=#ccc;fontSize=11;" vertex="1" parent="1"><mxGeometry x="600" y="170" width="200" height="50" as="geometry"/></mxCell>
        <mxCell id="34" value="中（文脈依存）" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#fff2cc;strokeColor=#ccc;fontSize=11;" vertex="1" parent="1"><mxGeometry x="800" y="170" width="200" height="50" as="geometry"/></mxCell>
        
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

---

## 使用方法

1. XMLを `.xml` ファイルとして保存
2. https://app.diagrams.net/ を開く
3. `File` → `Import from` → `Device` でXMLを読み込む
4. 図を編集してから `File` → `Export as` → `PNG/PDF/SVG` で出力

## HTMLファイルの編集方法

生成されたHTMLファイルをブラウザで開くと：
- **直接クリック**: テキストを直接編集可能
- **Ctrl+A → Ctrl+C**: 全体をコピー → Wordに貼り付け
- **Ctrl+P**: 印刷（PDF出力も可能）
- **F12 → Console**: `document.designMode='on'` で全体を編集モードに
