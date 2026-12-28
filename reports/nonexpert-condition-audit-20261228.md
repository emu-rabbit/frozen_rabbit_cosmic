# 非 Expert 配方球色更正

2026-12-28 核對固定遊戲資料 `284bb7f44b9c0976`／7.55。40 張配方均在 `RecipeLevelTable` 751，原始 `ConditionsFlag` 為 995，`Recipe.IsExpert` 為 false。逐張以任務、職業、產物、配方等級及製作數值對照下列任務頁，40 張均列通常、高品質、最高品質、低品質。穩定板另有繁中玩家回報在同張配方遇到最高品質。

Artisan 的非 Expert 模型也使用一般球色。玩家在發布前另回報已抽驗數張，未提供抽驗的配方清單或逐步紀錄。其餘配方的球色依任務資料頁與 Artisan 的模型核對。 [Artisan 球色模型](https://github.com/PunishXIV/Artisan/blob/main/Artisan/CraftingLogic/State.cs) · [原始等級表](https://github.com/xivapi/ffxiv-datamining/blob/c142b1269a76e9e3fffc42f984a5f193ba565ddc/csv/en/RecipeLevelTable.csv)

| Recipe ID | 產物 | 任務來源 |
| --- | --- | --- |
| 36991 | Temporary Collection Point Materials | [EX+: Temporary Collection Points（木工師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Temporary_Collection_Points_%28Carpenter%29#Recipes) |
| 36992 | Enriching Loft Bed | [EX+: High-performance Bedding（木工師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_High-performance_Bedding_%28Carpenter%29#Recipes) |
| 37000 | Enriching Colorful Sofa | [EX+: Habitation Improvement Plan III（木工師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Habitation_Improvement_Plan_III_%28Carpenter%29#Recipes) |
| 37048 | Lightning Rod Material | [EX+: Experimental Stormproof Components Resupply（鍛鐵匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Experimental_Stormproof_Components_Resupply_%28Blacksmith%29#Recipes) |
| 37049 | Survey Battery Pack | [EX+: Battery Packs（鍛鐵匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Battery_Packs_%28Blacksmith%29#Recipes) |
| 37057 | Stellascope Reflector | [EX+: Stellascope Parts III（鍛鐵匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Stellascope_Parts_III_%28Blacksmith%29#Recipes) |
| 37105 | Lightning Rod Stabilizer | [EX+: Experimental Stormproof Components Resupply（鑄甲匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Experimental_Stormproof_Components_Resupply_%28Armorer%29#Recipes) |
| 37106 | Survey Battery Pack | [EX+: Battery Packs（鑄甲匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Battery_Packs_%28Armorer%29#Recipes) |
| 37114 | Stellascope Reflector | [EX+: Stellascope Parts III（鑄甲匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Stellascope_Parts_III_%28Armorer%29#Recipes) |
| 37162 | Lightning Rod Plating | [EX+: Experimental Stormproof Components Resupply（金工師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Experimental_Stormproof_Components_Resupply_%28Goldsmith%29#Recipes) |
| 37163 | Survey Battery Pack | [EX+: Battery Packs（金工師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Battery_Packs_%28Goldsmith%29#Recipes) |
| 37171 | Stellascope Reflector | [EX+: Stellascope Parts III（金工師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Stellascope_Parts_III_%28Goldsmith%29#Recipes) |
| 37219 | Temporary Collection Point Materials | [EX+: Temporary Collection Points（皮革師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Temporary_Collection_Points_%28Leatherworker%29#Recipes) |
| 37220 | Enriching Loft Bed | [EX+: High-performance Bedding（皮革師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_High-performance_Bedding_%28Leatherworker%29#Recipes) |
| 37228 | Enriching Colorful Sofa | [EX+: Habitation Improvement Plan III（皮革師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Habitation_Improvement_Plan_III_%28Leatherworker%29#Recipes) |
| 37276 | Temporary Collection Point Materials | [EX+: Temporary Collection Points（裁衣匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Temporary_Collection_Points_%28Weaver%29#Recipes) |
| 37277 | Enriching Loft Bed | [EX+: High-performance Bedding（裁衣匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_High-performance_Bedding_%28Weaver%29#Recipes) |
| 37285 | Enriching Colorful Sofa | [EX+: Habitation Improvement Plan III（裁衣匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Habitation_Improvement_Plan_III_%28Weaver%29#Recipes) |
| 37333 | Worker's Skyr | [EX+: Stable Dairy Storage（鍊金術師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Stable_Dairy_Storage_%28Alchemist%29#Recipes) |
| 37334 | Ornamental Glass Plant | [EX+: Fermentation Research Results（鍊金術師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Fermentation_Research_Results_%28Alchemist%29#Recipes) |
| 37342 | Worker's Energy Jelly | [EX+: Omni-nutritious Meals III（鍊金術師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Omni-nutritious_Meals_III#Recipes) |
| 37390 | Worker's Skyr | [EX+: Stable Dairy Storage（調理師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Stable_Dairy_Storage_%28Culinarian%29#Recipes) |
| 37391 | Cultured Cabbage | [EX+: Fermentation Research Results（調理師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Fermentation_Research_Results_%28Culinarian%29#Recipes) |
| 37399 | Worker's Supplement Tray | [EX+: Superior Supplement Trays（調理師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Superior_Supplement_Trays#Recipes) |
| 37523 | Recycled Lumber | [EX+: Planetary Resource Utilization（木工師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Planetary_Resource_Utilization_%28Carpenter%29#Recipes) |
| 37525 | High-purity Oizys Resin | [EX+: Organic Material Advanced Processing（木工師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Organic_Material_Advanced_Processing_%28Carpenter%29#Recipes) |
| 37559 | Gravity Generator Expansion Component | [EX+: Gravity Generator Miniaturization II（鍛鐵匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Gravity_Generator_Miniaturization_II_%28Blacksmith%29#Recipes) |
| 37561 | Voyagers' Goblet | [EX+: Voyager Artifact Restoration（鍛鐵匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Voyager_Artifact_Restoration_%28Blacksmith%29#Recipes) |
| 37595 | Gravity Generator Expansion Component | [EX+: Gravity Generator Miniaturization II（鑄甲匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Gravity_Generator_Miniaturization_II_%28Armorer%29#Recipes) |
| 37597 | Voyagers' Decorative Plate | [EX+: Voyager Artifact Restoration（鑄甲匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Voyager_Artifact_Restoration_%28Armorer%29#Recipes) |
| 37631 | Gravity Generator Expansion Component | [EX+: Gravity Generator Miniaturization II（金工師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Gravity_Generator_Miniaturization_II_%28Goldsmith%29#Recipes) |
| 37633 | Voyagers' Plaque | [EX+: Voyager Artifact Restoration（金工師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Voyager_Artifact_Restoration_%28Goldsmith%29#Recipes) |
| 37667 | Recycled Leather | [EX+: Planetary Resource Utilization（皮革師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Planetary_Resource_Utilization_%28Leatherworker%29#Recipes) |
| 37669 | Oizys Twine | [EX+: Organic Material Advanced Processing（皮革師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Organic_Material_Advanced_Processing_%28Leatherworker%29#Recipes) |
| 37703 | Recycled Cloth | [EX+: Planetary Resource Utilization（裁衣匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Planetary_Resource_Utilization_%28Weaver%29#Recipes) |
| 37705 | Oizys Twine | [EX+: Organic Material Advanced Processing（裁衣匠）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Organic_Material_Advanced_Processing_%28Weaver%29#Recipes) |
| 37739 | Survey Hi-Ether | [EX+: Terminal Restoration Supplies（鍊金術師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Terminal_Restoration_Supplies_%28Alchemist%29#Recipes) |
| 37741 | Survey Aqua Regia | [EX+: Excavation Materials（鍊金術師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Excavation_Materials_%28Alchemist%29#Recipes) |
| 37775 | Survey Dried Ether | [EX+: Terminal Restoration Supplies（調理師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Terminal_Restoration_Supplies_%28Culinarian%29#Recipes) |
| 37777 | Survey Lubricant | [EX+: Excavation Materials（調理師）](https://ffxiv.consolegameswiki.com/wiki/EX%2B%3A_Excavation_Materials_%28Culinarian%29#Recipes) |

## 資料與驗證

- 匯入器為這批資料保存原始旗標 995，以有效旗標 15 建立配方與 mechanics family。40 張以外的 generated recipe rows 逐張比對相同。兩個修正後規則及品質目標相同的 family 合併，總數由 90 變 89。解壓比較新舊任務資料包，只差 catalog identity。
- 通常之後可以隨機出現通常、高品質或最高品質。消耗最高品質後固定轉為低品質，低品質下一次推進後回到通常。面板與 Web WASM 共用 catalog 的有效球色；求解策略與倍率程式沿用原版。
- 穩定板 Recipe 37105 用本機 Web WASM 重播。製作精度／加工精度／CP 為 5408／5237／722，所有技能假定成功。全通常 41 手完工（品質 14929／19400），只在觀察後回報高品質的路徑 35 手滿品質完工，含最高品質的固定球序 30 手滿品質完工。三條路徑中，無進展、品質或耐久收益的連續觀察／秘訣最多一手。含最高品質的路徑用集中加工後正確轉為低品質。
- 本機瀏覽器用正式建置及預設巧匠面板 5408／5237／749 驗證。穩定板起手後可回報最高品質，求解器推薦集中加工，接著依序回報低品質與通常仍能繼續求解。

[WASM 回歸測試](../tests/webPlannerWasm.test.ts) · [先前採用原始旗標的評測](nonexpert-cosmic-support-20261121.md)
