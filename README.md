 # Claude Knowledge Extractor                                                                                                                                                                             
                                                                                                                                                                                                           
  从对话中提取碎片化知识，自动分类并存储到 Obsidian vault，遵循 Karpathy LLM Wiki 标准格式。                                                                                                               
                                                                                                                                                                                                           
  ## 功能                                                                                                                                                                                                  
                                                                                                                                                                                                           
  - 自动识别对话中的碎片化知识                                                                                                                                                                             
  - 自动分类：Coding / 专业 / 其他                                                                                                                                                                         
  - 双层存储：raw（原始素材）+ wiki（结构化输出）                                                                                                                                                          
  - 自动同步 index.md 和 log.md                                                                                                                                                                            
  - 支持双向链接                                                                                                                                                                                           
                                                                                                                                                                                                           
  ## 知识分类                                                                                                                                                                                              
                                                                                                                                                                                                           
  | 分类 | raw/ 目录 | wiki/ type |                                                                                                                                                                        
  |-----|----------|------------|                                                                                                                                                                          
  | Coding | raw/10-coding/ | entity / concept |                                                                                                                                                           
  | 专业 | raw/20-professional/ | concept |                                                                                                                                                                
  | 其他 | raw/30-other/ | synthesis |                                                                                                                                                                     
                                                                                                                                                                                                           
  ## 安装                                                                                                                                                                                                  
                                                                                                                                                                                                           
  1. 克隆到 vault 的 `.claude/skills` 目录：                                                                                                                                                               
                                                                                                                                                                                                           
  ```bash                                                                                                                                                                                                  
  git clone https://github.com/wangjin866/claude-knowledge-extractor.git your-vault/.claude/skills/knowledge-extractor                                                                                     
                                                                                                                                                                                                           
  2. 重启 Claude Code                                                                                                                                                                                      
                                                                                                                                                                                                           
  使用                                                                                                                                                                                                     
                                                                                                                                                                                                           
  在 Obsidian Vault 中触发：                                                                                                                                                                               
                                                                                                                                                                                                           
  /extract                                                                                                                                                                                                 
                                                                                                                                                                                                           
  参考                                                                                                                                                                                                     
                                                                                                                                                                                                           
  基于 https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f 架构
