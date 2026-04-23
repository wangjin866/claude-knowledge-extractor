 name: knowledge-extractor                                                                                                                                                                                
  description: 从对话中提取碎片化知识，输出为 LLM Wiki 标准格式，存储到 Obsidian vault                                                                                                                     
  ---                                                                                                                                                                                                      
                                                                                                                                                                                                           
  # Knowledge Extractor                                                                                                                                                                                    
                                                                                                                                                                                                           
  从对话中提取碎片化知识，自动分类并存储到 Obsidian vault，遵循 Karpathy LLM Wiki 标准格式。                                                                                                               
                                                                                                                                                                                                           
  ## 存储结构（LLM Wiki 标准）                                                                                                                                                                             
                                                                                                                                                                                                           
  Obsidian Vault/                                                                                                                                                                                          
  ├── raw/                           # 原始素材（只读）                                                                                                                                                    
  │   ├── 01-articles/              # 文章/博客                                                                                                                                                            
  │   ├── 02-papers/                # 论文                                                                                                                                                                 
  │   ├── 03-transcripts/           # 访谈/对话                                                                                                                                                            
  │   ├── 10-coding/                # 代码知识                                                                                                                                                             
  │   ├── 20-professional/          # 专业知识                                                                                                                                                             
  │   └── 30-other/                # 其他知识                                                                                                                                                              
  ├── wiki/                         # 编译输出（可写）                                                                                                                                                     
  │   ├── concepts/                 # 概念/方法论                                                                                                                                                          
  │   ├── entities/                 # 实体（人物/工具/产品）                                                                                                                                               
  │   ├── sources/                  # 素材摘要                                                                                                                                                             
  │   ├── syntheses/                # 综合分析                                                                                                                                                             
  │   ├── index.md                  # 总目录                                                                                                                                                               
  │   └── log.md                    # 操作日志                                                                                                                                                             
  └── assets/                       # 媒体资源                                                                                                                                                             
                                                                                                                                                                                                           
  ## 知识分类映射                                                                                                                                                                                          
                                                                                                                                                                                                           
  | 对话分类 | raw/ 目录 | wiki/ type | wiki/ 子目录 |                                                                                                                                                     
  |---------|----------|------------|-------------|                                                                                                                                                        
  | Coding | raw/10-coding/ | entity | entities（工具）/concepts（概念） |                                                                                                                                 
  | 专业 | raw/20-professional/ | concept | concepts |                                                                                                                                                     
  | 其他 | raw/30-other/ | synthesis | sources |                                                                                                                                                           
                                                                                                                                                                                                           
  ## 执行流程                                                                                                                                                                                              
                                                                                                                                                                                                           
  ### 1. 提取知识                                                                                                                                                                                          
                                                                                                                                                                                                           
  分析当前会话上下文，识别：                                                                                                                                                                               
  - 代码片段和编程技巧 → Coding                                                                                                                                                                            
  - 工具/命令使用方法 → Coding                                                                                                                                                                             
  - 概念解释和原理 → 专业                                                                                                                                                                                  
  - 学科知识/行业知识 → 专业                                                                                                                                                                               
  - 想法/观点/思考 → 其他                                                                                                                                                                                  
                                                                                                                                                                                                           
  ### 2. 自动分类                                                                                                                                                                                          
                                                                                                                                                                                                           
  根据内容自动判断分类：                                                                                                                                                                                   
                                                                                                                                                                                                           
  | 判断依据 | 分类 |                                                                                                                                                                                      
  |---------|------|                                                                                                                                                                                       
  | 代码、命令、工具、API、框架 | Coding → raw/10-coding/ |                                                                                                                                                
  | 概念、原理、学科知识、行业知识 | 专业 → raw/20-professional/ |                                                                                                                                         
  | 想法、观点、闲聊、情绪 | 其他 → raw/30-other/ |                                                                                                                                                        
                                                                                                                                                                                                           
  ### 3. 生成 raw 文件                                                                                                                                                                                     
                                                                                                                                                                                                           
  保存到 `raw/{分类}/`：                                                                                                                                                                                   
  - 文件名：`{日期}-{标题}.md`                                                                                                                                                                             
  - 内容：原始对话上下文 + 知识要点                                                                                                                                                                        
                                                                                                                                                                                                           
  ### 4. 生成 wiki 文件                                                                                                                                                                                    
                                                                                                                                                                                                           
  保存到 `wiki/{type}/{标题}.md`：                                                                                                                                                                         
                                                                                                                                                                                                           
  **Frontmatter 格式（必须）**：                                                                                                                                                                           
  ```yaml                                                                                                                                                                                                  
  ---                                                                                                                                                                                                      
  title: "知识标题"                                                                                                                                                                                        
  type: concept | entity | source | synthesis                                                                                                                                                              
  tags: [标签1, 标签2]                                                                                                                                                                                     
  sources: [关联的raw文件相对路径]                                                                                                                                                                         
  last_updated: YYYY-MM-DD                                                                                                                                                                                 
  ---                                                                                                                                                                                                      
                                                                                                                                                                                                           
  正文结构：                                                                                                                                                                                               
  ## 定义                                                                                                                                                                                                  
  [知识的核心定义]                                                                                                                                                                                         
                                                                                                                                                                                                           
  ## 关键要点                                                                                                                                                                                              
  - 要点1                                                                                                                                                                                                  
  - 要点2                                                                                                                                                                                                  
                                                                                                                                                                                                           
  ## 原始上下文                                                                                                                                                                                            
  > 提取时的对话片段                                                                                                                                                                                       
                                                                                                                                                                                                           
  ## 关联连接                                                                                                                                                                                              
  - [[相关概念1]]                                                                                                                                                                                          
  - [[相关概念2]]                                                                                                                                                                                          
                                                                                                                                                                                                           
  5. 更新 index.md                                                                                                                                                                                         
                                                                                                                                                                                                           
  新增知识后，同步更新 wiki/index.md：                                                                                                                                                                     
  ## [Concepts|Entities|Sources]                                                                                                                                                                           
  - [[页面标题]] — 一句话描述                                                                                                                                                                              
                                                                                                                                                                                                           
  6. 追加 log.md                                                                                                                                                                                           
                                                                                                                                                                                                           
  记录操作到 wiki/log.md（Append-only）：                                                                                                                                                                  
  ## [YYYY-MM-DD] extract | 提取知识                                                                                                                                                                       
  - **新增**: [[页面标题]]                                                                                                                                                                                 
  - **分类**: [Coding/专业/其他]                                                                                                                                                                           
                                                                                                                                                                                                           
  使用示例                                                                                                                                                                                                 
                                                                                                                                                                                                           
  用户: /extract                                                                                                                                                                                           
                                                                                                                                                                                                           
  Agent: 从本会话提取到 2 条知识：                                                                                                                                                                         
                                                                                                                                                                                                           
  1. [Coding] Claude Code Skill 系统                                                                                                                                                                       
     → raw/10-coding/2026-04-23-Claude-Code-Skill系统.md                                                                                                                                                   
     → wiki/entities/Claude_Code_Skill.md                                                                                                                                                                  
                                                                                                                                                                                                           
  2. [专业] 408 Request Timeout 根因分析                                                                                                                                                                   
     → raw/20-professional/2026-04-23-HTTP-408超时分析.md                                                                                                                                                  
     → wiki/concepts/HTTP_408_Timeout.md                                                                                                                                                                   
                                                                                                                                                                                                           
  已更新 index.md 和 log.md                                                                                                                                                                                
                                                                                                                                                                                                           
  配置                                                                                                                                                                                                     
                                                                                                                                                                                                           
  - 默认 vault：C:/Users/infin/Documents/Obsidian Vault/碎片化知识积累/                                                                                                                                    
  - 指定 vault：/extract --vault "路径"                                                                                                                                                                    
  - 指定分类：/extract --category coding                                                                                                                                                                   
                                                                                                                                                                                                           
  ▎ 触发 /extract 后，文档自动存储到 {vault}/raw/{分类}/                                                                                                                                                   
                                                                                                                                                                                                           
  关键约束                                                                                                                                                                                                 
                                                                                                                                                                                                           
  1. raw 只读：raw/ 目录绝不修改，只新增                                                                                                                                                                   
  2. wiki 可写：在 wiki/ 创建/更新概念页面                                                                                                                                                                 
  3. 双链必须：每个 wiki 页面必须有 ## 关联连接                                                                                                                                                            
  4. index 同步：新增页面必须更新 index.md                                                                                                                                                                 
  5. log 追加：操作记录只追加，不覆盖  
