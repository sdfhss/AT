graph TD
    %% 定义样式
    classDef greyArea fill:#f0f0f0,stroke:#666,stroke-width:2px,color:#333;
    classDef blueArea fill:#e6f7ff,stroke:#1890ff,stroke-width:2px,color:#000;
    classDef greenArea fill:#f6ffed,stroke:#52c41a,stroke-width:2px,color:#000;
    classDef orangeArea fill:#fff7e6,stroke:#fa8c16,stroke-width:2px,color:#000;
    classDef lossStyle stroke-dasharray: 5 5, stroke:#ff0000, color:#ff0000;

    %% ---------------------------------------------------------
    %% 灰色区域：输入与目标
    %% ---------------------------------------------------------
    subgraph Gray_Area [灰色区域: 输入与目标]
        direction TB
        InputNode[/"输入历史窗口<br/>X (t:t+L-1)"/]
        TargetNode[/"真实目标<br/>Y"/]
    end
    class Gray_Area greyArea

    %% ---------------------------------------------------------
    %% 蓝色部分：形状分支
    %% ---------------------------------------------------------
    subgraph Blue_Shape [蓝色部分: 形状分支]
        direction TB
        Norm[逐变量归一化]
        ShapeEnc["形状编码器 f_shape"]
        ShapeVec("形状编码向量 s<br/>(长度 d_s)")
        ProtoSet{{"原型集合 C"}}
        Matching["匹配 & 聚类计算"]
        Membership["隶属度向量 μ"]
        Centroid("模糊原型重心 c_bar")
        
        InputNode --> Norm
        Norm --> ShapeEnc
        ShapeEnc --> ShapeVec
        ShapeVec --> Matching
        ProtoSet --> Matching
        Matching --> Membership
        Matching --> Centroid
    end
    class Blue_Shape blueArea

    %% ---------------------------------------------------------
    %% 绿色部分：主干分支
    %% ---------------------------------------------------------
    subgraph Green_Backbone [绿色部分: 主干分支]
        direction TB
        BackboneNet["主干网络<br/>(GCN + 多头自注意力)"]
        HiddenRep("隐藏表示 h 或 H")
        MainDec["主解码器 g_main"]
        MainPred[/"主预测 Y_main"/]
        
        InputNode -->|原始序列| BackboneNet
        BackboneNet --> HiddenRep
        HiddenRep --> MainDec
        MainDec --> MainPred
    end
    class Green_Backbone greenArea

    %% ---------------------------------------------------------
    %% 橙色部分：原型分支
    %% ---------------------------------------------------------
    subgraph Orange_Proto [橙色部分: 原型分支]
        direction TB
        ProtoHeads["轻量级预测头 g_k"]
        ProtoIndivPreds["各原型预测 Y^(k)"]
        WeightedSum["加权求和<br/>(基于 μ)"]
        ProtoFinalPred[/"原型加权预测 Y_proto"/]

        ProtoSet --> ProtoHeads
        ProtoHeads --> ProtoIndivPreds
        ProtoIndivPreds --> WeightedSum
        Membership -->|权重| WeightedSum
        WeightedSum --> ProtoFinalPred
    end
    class Orange_Proto orangeArea

    %% ---------------------------------------------------------
    %% 损失函数 (虚线连接)
    %% ---------------------------------------------------------
    %% 重构误差 L_rec
    MainPred -.->|L_rec| TargetNode
    
    %% 一致性误差 L_agree
    MainPred -.->|L_agree| ProtoFinalPred
    
    %% 聚类相关误差 (L_center, L_sep, L_ent)
    ShapeVec -.->|L_center / L_sep| ProtoSet
    Membership -.->|L_ent| Matching

    %% 布局微调连接（隐式）
    ShapeVec ~~~ BackboneNet
