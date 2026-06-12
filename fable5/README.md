 ▎ Fable 5 is here! Our newest model for complex, long-running work
 ▎ Included in your plan limits until Jun 22, then switch to usage credits to continue.

❯ 以電視特別節目的 3D 運鏡方式和特效來介紹八國聯軍之役（1900年,從大沽口到北京的進軍）,把地形、地名、鐵路、河流、砲台與軍艦標示出來。
  陣營與顏色（雙層識別制）：

  八國聯軍統一以藍色系標示,但每一國須以各自國旗清楚識別:日本、俄國、英國、法國、美國、德國、義大利、奧匈帝國。各國軍旗需可清楚辨認其國別。
  清軍(帝國正規軍,如武衛軍、甘軍)以黃色標示。
  義和團以紅色標示。

  時間軸戰役流程(以時間軸顯示各軍勢的陣型、移動方向、將領姓名、重大事件、各軍戰力)：

  西摩爾遠征 / 廊坊之戰(6月)——聯軍沿京津鐵路北上受阻撤退(將領:西摩爾;清軍:聶士成、董福祥)
  大沽口之戰(6/17)——聯軍艦隊砲擊並攻佔大沽砲台(海河口、渤海灣)
  天津之戰(6–7月)——聯軍圍攻並攻陷天津租界與城區(聶士成戰死)
  使館區之圍(東交民巷,55天圍城)與西什庫教堂之圍
  進軍北京(8月初,聯軍約2萬沿海河/鐵路推進:楊村→北倉→通州→北京)
  北京陷落(8/14–15,聯軍破城門解圍使館,慈禧光緒西逃)

  地形與要素標示: 渤海灣、海河、大沽砲台、天津租界、京津鐵路、廊坊、通州、北京城門(朝陽門、廣渠門等)、東交民巷使館區、紫禁城。
  史實時序校正(重要):
  各將領須依正確的「登場時間」出現在對應戰役,不可時序錯置。特別注意:聯軍總司令瓦德西(Waldersee)是在北京陷落之後才到任,前期戰役(西摩爾遠征、大沽、天
  津、進軍北京)不得出現他;前期實際指揮者應為西摩爾、蓋斯利(Gaselee)、各國分遣隊指揮官等。每位將領的標籤須標明其首次登場的日期/戰役。
  兵力數據標註: 各陣營與各國的「各軍戰力」數值須附上資料來源備註(例如標明出處或估計範圍),避免憑空配重。須反映史實差異:日本、俄國出兵最多,美國、德國
  等相對較少,且各國參戰時點不同——進軍北京的聯軍約2萬,後續總兵力更多。兵力面板須能顯示各國的概略人數與其投入的時間點。
  特效需求:

  計策/戰術發動效果(義和團夜襲與「刀槍不入」、聯軍協同砲擊、鐵路裝甲列車推進、海河運補與艦砲支援)
  槍炮特效(現代步槍、馬克沁機槍、野戰砲、艦砲轟擊)
  天氣特效(1900年夏季酷暑、降雨對行軍影響)
  軍隊與軍艦狀態特效(兵力消耗、士氣、艦艇砲擊狀態)

  看起來要像遊戲讓玩家可互動,或像歷史節目自動播放,應可自由移動照相機角度。
  使用單一 html 檔完成

● 我會先載入相關技能,再以單一 HTML 檔打造這個八國聯軍 1900 戰役的 3D 互動式電視特別節目。

● Skill(superpowers:brainstorming)
  ⎿  Successfully loaded skill

● PowerShell(Get-ChildItem -Force | Select-Object Name, Length; git log --oneline -5 2>$null)
  ⎿  Error: Exit code 128
     Name Length
     ---- ------
     .git

● Empty repository — fresh build. Loading the frontend-design skill before writing the page.

● Skill(frontend-design:frontend-design)
  ⎿  Successfully loaded skill

● Resuming the build — writing index.html in sequential chunks (HTML/CSS shell first, then data, scene, units, effects, and the timeline engine),
  stitched together with placeholder markers.

● Write(index.html)
  ⎿  Wrote 274 lines to index.html
       2 <html lang="zh-Hant">
       3 <head>
       4 <meta charset="UTF-8">
       5 <meta name="viewport" content="width=device-width, initial-scale=1.0">
       6 <title>1900 庚子國變 · 八國聯軍之役 — 3D 戰役特別節目</title>
       7 <link rel="preconnect" href="https://fonts.googleapis.com">
       8 <link href="https://fonts.googleapis.com/css2?family=Noto+Serif+TC:wght@400;600;700;900&family=Cormorant+Garamond:wght@500;700&displ
         ay=swap" rel="stylesheet">
       9 <style>
      10 :root{
     … +269 lines (ctrl+o to expand)

● Update(index.html)
  ⎿  Added 95 lines, removed 1 line
      268  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js"></script>
      269  <script>
      270  "use strict";
      271 -/*__C2__*/
      271 +/* ================= 歷史資料層 ================= */
      272 +const COLOR = { ally:0x3d7dd8, qing:0xe8b820, boxer:0xc43a2e };
      273 +
      274 +/* 各國旗繪製函式（canvas 2D, w=64 h=42）—— 國旗為國籍識別 */
      275 +const FLAG_PAINTERS = {
      276 +  jp(c){const g=c.getContext('2d');g.fillStyle='#fff';g.fillRect(0,0,64,42);
      277 +    g.fillStyle='#bc002d';g.beginPath();g.arc(32,21,12,0,7);g.fill();},
      278 +  ru(c){const g=c.getContext('2d');['#fff','#0039a6','#d52b1e'].forEach((col,i)=>{g.fillStyle=col;g.fillRect(0,i*14,64,14);});},
      279 +  gb(c){const g=c.getContext('2d');g.fillStyle='#012169';g.fillRect(0,0,64,42);
      280 +    g.strokeStyle='#fff';g.lineWidth=8;g.beginPath();g.moveTo(0,0);g.lineTo(64,42);g.moveTo(64,0);g.lineTo(0,42);g.stroke();
      281 +    g.strokeStyle='#C8102E';g.lineWidth=3;g.beginPath();g.moveTo(0,0);g.lineTo(64,42);g.moveTo(64,0);g.lineTo(0,42);g.stroke();
      282 +    g.strokeStyle='#fff';g.lineWidth=12;g.beginPath();g.moveTo(32,0);g.lineTo(32,42);g.moveTo(0,21);g.lineTo(64,21);g.stroke();
      283 +    g.strokeStyle='#C8102E';g.lineWidth=7;g.beginPath();g.moveTo(32,0);g.lineTo(32,42);g.moveTo(0,21);g.lineTo(64,21);g.stroke();}
          +,
      284 +  fr(c){const g=c.getContext('2d');['#002395','#fff','#ED2939'].forEach((col,i)=>{g.fillStyle=col;g.fillRect(i*21.3,0,21.4,42);});
          +},
      285 +  us(c){const g=c.getContext('2d');g.fillStyle='#B22234';g.fillRect(0,0,64,42);
      286 +    g.fillStyle='#fff';for(let i=1;i<7;i+=2)g.fillRect(0,i*6,64,6);
      287 +    g.fillStyle='#3C3B6E';g.fillRect(0,0,28,24);
      288 +    g.fillStyle='#fff';for(let y=0;y<4;y++)for(let x=0;x<5;x++)g.fillRect(3+x*5.4,2.5+y*5.4,2,2);},
      289 +  de(c){const g=c.getContext('2d');['#000','#fff','#DD0000'].forEach((col,i)=>{g.fillStyle=col;g.fillRect(0,i*14,64,14);});},
      290 +  it(c){const g=c.getContext('2d');['#009246','#fff','#CE2B37'].forEach((col,i)=>{g.fillStyle=col;g.fillRect(i*21.3,0,21.4,42);});
      291 +    const g2=c.getContext('2d');g2.strokeStyle='#0a4cad';g2.lineWidth=1.5;g2.strokeRect(26,14,12,14);},
      292 +  at(c){const g=c.getContext('2d');['#ED2939','#fff','#ED2939'].forEach((col,i)=>{g.fillStyle=col;g.fillRect(0,i*14,64,14);});},
      293 +  qing(c){const g=c.getContext('2d');g.fillStyle='#e8b820';g.fillRect(0,0,64,42);
      294 +    g.strokeStyle='#1a4a8a';g.lineWidth=2.5;
      295 +    g.beginPath();g.moveTo(8,30);g.bezierCurveTo(18,8,40,6,52,16);g.bezierCurveTo(44,14,36,18,34,24);g.stroke();
      296 +    g.fillStyle='#c43a2e';g.beginPath();g.arc(48,12,4,0,7);g.fill();},
      297 +  boxer(c){const g=c.getContext('2d');g.fillStyle='#c43a2e';g.fillRect(0,0,64,42);
      298 +    g.fillStyle='#f3d692';g.font='bold 26px serif';g.textAlign='center';g.textBaseline='middle';g.fillText('義',32,22);}
      299 +};
      300 +function makeFlagCanvas(key,w=64,h=42){const c=document.createElement('canvas');c.width=w;c.height=h;
      301 +  (FLAG_PAINTERS[key]||FLAG_PAINTERS.qing)(c);return c;}
      302 +
      303 +/* 八國資料：兵力為估計值（來源見資料備註）。strength=直隸戰場總投入概數, column=8月進京縱隊 */
      304 +const NATIONS = [
      305 + {id:'jp',name:'日本',  strength:20800,column:10000,enter:'6月上旬（先遣）→ 7月（第五師團）',cmd:'山口素臣（8/4 進京縱隊）',note:'
          +出兵最多。福島安正 6 月先行。'},
      306 + {id:'ru',name:'俄國',  strength:13000,column:4000, enter:'6月（旅順調兵）',cmd:'李涅維奇 Linevich（8/4）',note:'直隸方面；另在滿
          +洲大規模用兵。'},
      307 + {id:'gb',name:'英國',  strength:12000,column:3000, enter:'6月（多為印度兵）',cmd:'西摩爾（6/10）→ 蓋斯利 Gaselee（7月底）',note:'
          +海軍中將西摩爾率先遠征。'},
      308 + {id:'fr',name:'法國',  strength:3400, column:800,  enter:'6–7月（自越南調兵）',cmd:'弗雷 Frey（8月）',note:''},
      309 + {id:'us',name:'美國',  strength:3400, column:2000, enter:'7月（自菲律賓調兵）',cmd:'沙飛 Chaffee（7月底）',note:'第9、14步兵團。'
          +},
      310 + {id:'de',name:'德國',  strength:900,  column:200,  enter:'6月（艦隊陸戰隊）',cmd:'（東亞軍團 17,000 人於陷落後抵達）',note:'前期
          +僅艦上兵力。'},
      311 + {id:'it',name:'義大利',strength:85,   column:80,   enter:'6月（艦上水兵）',cmd:'',note:'兵力最少之一。'},
      312 + {id:'at',name:'奧匈帝國',strength:75, column:75,   enter:'6月（艦上水兵）',cmd:'',note:'僅巡洋艦Zenta水兵。'},
      313 +];
      314 +const QING_FORCES = [
      315 + {id:'qing',name:'清軍（武衛軍・甘軍等）',strength:70000,cmd:'聶士成（武衛前軍）・董福祥（甘軍）・馬玉崑・宋慶・榮祿（武衛中軍）',
      316 +  note:'直隸戰場正規軍概數；裝備毛瑟槍與克虜伯砲。'},
      317 + {id:'boxer',name:'義和團',strength:100000,cmd:'（民團，無統一指揮）',
      318 +  note:'人數浮動極大（數萬至十餘萬），多持刀矛，信「刀槍不入」。'},
      319 +];
      320 +
      321 +/* ============ 世界座標（x 東, z 南；單位≈公里/1.6） ============ */
      322 +const P = {
      323 +  beijing:[-58,-52], tongzhou:[-36,-44], langfang:[-12,-10],
      324 +  yangcun:[6,6], beicang:[13,18], tianjin:[18,28], xigu:[14,22],
      325 +  tanggu:[48,50], dagu:[58,57], dagumouth:[64,60],
      326 +  legation:[-57.2,-51.2], church:[-60.5,-53.8], forbidden:[-58.5,-52.8],
      327 +  bohai:[86,70],
      328 +};
      329 +const V3=(p,y=0)=>new THREE.Vector3(p[0],y,p[1]);
      330 +/* 海河（大沽→天津）與北運河（天津→通州）控制點 */
      331 +const RIVER_HAI = [[66,62],[58,57],[50,52],[44,46],[36,42],[28,36],[22,31],[18,28]];
      332 +const RIVER_BEIYUN = [[18,28],[14,22],[13,18],[9,11],[6,6],[-2,-6],[-12,-18],[-22,-30],[-30,-38],[-36,-44]];
      333 +const RIVER_TONGHUI = [[-36,-44],[-44,-47],[-52,-50],[-57,-51.5]];
      334 +/* 京津鐵路（北京→豐臺→廊坊→楊村→天津→塘沽→大沽） */
      335 +const RAIL = [[-58,-50],[-50,-42],[-38,-30],[-26,-20],[-12,-10],[-2,-2],[6,6],[12,16],[18,26],[26,34],[36,42],[48,50],[57,55]];
      336 +
      337 +/* ============ 將領（首次登場時間嚴格校正） ============ */
      338 +/* 瓦德西 Waldersee：8/7 始推舉、10/17 進駐北京 —— 僅出現於「北京陷落後」尾聲 */
      339 +const GENERALS = {
      340 +  seymour:{name:'西摩爾 E. Seymour',side:'ally',nat:'gb',debut:'6/10 西摩爾遠征'},
      341 +  nie:{name:'聶士成',side:'qing',debut:'6月中 廊坊・天津（7/9 八里台戰死）'},
      342 +  dong:{name:'董福祥',side:'qing',debut:'6/18 廊坊（甘軍）'},
      343 +  ma:{name:'馬玉崑',side:'qing',debut:'7月 天津'},
      344 +  song:{name:'宋慶',side:'qing',debut:'7月 北倉'},
      345 +  ronglu:{name:'榮祿',side:'qing',debut:'6/20 圍攻使館（武衛中軍）'},
      346 +  luo:{name:'羅榮光',side:'qing',debut:'6/17 大沽砲台'},
      347 +  gaselee:{name:'蓋斯利 A. Gaselee',side:'ally',nat:'gb',debut:'7月底 抵天津・8/4 率軍進京'},
      348 +  yamaguchi:{name:'山口素臣',side:'ally',nat:'jp',debut:'7月 天津・8/4 進京（日第五師團）'},
      349 +  linevich:{name:'李涅維奇 N. Linevich',side:'ally',nat:'ru',debut:'8/4 進京（俄軍）'},
      350 +  chaffee:{name:'沙飛 A. Chaffee',side:'ally',nat:'us',debut:'7月底 抵華・8/4 進京（美軍）'},
      351 +  fukushima:{name:'福島安正',side:'ally',nat:'jp',debut:'6月底 天津（日先遣）'},
      352 +  waldersee:{name:'瓦德西 A. v. Waldersee',side:'ally',nat:'de',debut:'※北京陷落後：9月底抵津、10/17 進駐北京'},
      353 +};
      354 +
      355 +/* ============ 六大戰役階段 ============ */
      356 +const PHASES = [
      357 + {id:0,date:'6/10–26',name:'西摩爾遠征・廊坊',t0:0,  t1:120},
      358 + {id:1,date:'6/16–17',name:'大沽口之戰',     t0:120,t1:215},
      359 + {id:2,date:'6月–7/14',name:'天津之戰',       t0:215,t1:330},
      360 + {id:3,date:'6/20起', name:'使館區之圍 55天', t0:330,t1:430},
      361 + {id:4,date:'8/4–13', name:'進軍北京',        t0:430,t1:560},
      362 + {id:5,date:'8/14–15',name:'北京陷落',        t0:560,t1:680},
      363 +];
      364 +const TOTAL_T = 680;
      365 +/*__C3__*/
      366  </script>
      367  </body>
      368  </html>

● Chunk 3: unit movement tracks and the event/caption timeline.

● Update(index.html)
  ⎿  Added 170 lines, removed 1 line
      362   {id:5,date:'8/14–15',name:'北京陷落',        t0:560,t1:680},
      363  ];
      364  const TOTAL_T = 680;
      365 -/*__C3__*/
      365 +/* 北京城精確化座標（內城/外城/城門） */
      366 +P.legation=[-57,-53.2]; P.church=[-59.4,-50.6]; P.forbidden=[-58,-51.4];
      367 +const BJ={cx:-58,cz:-51.5,half:2.2,outZ0:-53.7,outZ1:-56.3,outX0:-60.8,outX1:-55.2};
      368 +const GATES=[
      369 + {n:'朝陽門',p:[-55.8,-50.6]},{n:'東便門',p:[-55.4,-53.7]},{n:'廣渠門',p:[-55.2,-55.0]},
      370 + {n:'正陽門',p:[-58,-53.7]},{n:'崇文門',p:[-56.6,-53.7]},{n:'德勝門',p:[-59.2,-49.3]},
      371 + {n:'西直門',p:[-60.2,-50.4]},{n:'水門(御河閘)',p:[-57.4,-53.7],small:1},
      372 +];
      373 +
      374 +/* ============ 軍勢移動軌跡（keyframe: [t, x, z, hp, vis]） ============ */
      375 +const UNITS=[
      376 + {id:'u_seymour',label:'西摩爾縱隊 2,100',side:'ally',flags:['gb','de','ru','fr','us','jp','it','at'],n:2100,train:1,
      377 +  kf:[[0,18,28,1,1],[25,-12,-10,1,1],[40,-12,-10,.95,1],[55,-10,-6,.85,1],[70,2,2,.8,1],[85,14,22,.78,1],[110,14,22,.85,1],[118,18
          +,28,.85,1],[130,18,28,.85,0]]},
      378 + {id:'q_nie',label:'聶士成・武衛前軍 約10,000',side:'qing',flags:['qing'],n:10000,gen:'nie',
      379 +  kf:[[0,8,16,1,1],[30,-6,-4,1,1],[55,-4,0,.95,1],[80,10,20,.9,1],[215,12,26,.9,1],[255,14,31,.8,1],[272,14,31,.45,1],[290,8,22,.4
          +,1],[330,6,18,.35,0]]},
      380 + {id:'q_dong',label:'董福祥・甘軍 約9,000',side:'qing',flags:['qing'],n:9000,gen:'dong',
      381 +  kf:[[0,-58,-52,1,1],[35,-16,-12,1,1],[60,-14,-10,.92,1],[90,-58,-52,.92,1],[330,-56.5,-50.5,.92,1],[600,-57,-50,.6,1],[650,-70,-
          +56,.5,1],[665,-75,-58,.5,0]]},
      382 + {id:'b_rail',label:'義和團（京津鐵路沿線）約15,000',side:'boxer',flags:['boxer'],n:15000,
      383 +  kf:[[0,-20,-16,1,1],[40,-12,-9,1,1],[60,-10,-8,.7,1],[90,-18,-14,.6,1],[120,-20,-16,.5,0]]},
      384 + {id:'q_dagu',label:'羅榮光・大沽守軍 約3,000',side:'qing',flags:['qing'],n:3000,gen:'luo',
      385 +  kf:[[0,58,57,1,1],[152,58,57,.9,1],[180,58,57,.35,1],[186,58,57,.2,0]]},
      386 + {id:'u_landing',label:'聯軍登陸部隊 約5,000',side:'ally',flags:['ru','jp','gb','de'],n:5000,
      387 +  kf:[[183,52,52,1,0],[185,52,52,1,1],[205,36,42,1,1],[215,24,33,1,1],[240,20,30,1,1],[330,18,28,1,1],[432,18,28,1,0]]},
      388 + {id:'u_tj',label:'天津租界守軍 約2,400',side:'ally',flags:['ru','gb','fr','us'],n:2400,
      389 +  kf:[[213,20,30,1,0],[215,20,30,1,1],[260,20,30,.85,1],[330,20,30,.8,1],[340,20,30,.8,0]]},
      390 + {id:'b_tj',label:'義和團（天津）約20,000',side:'boxer',flags:['boxer'],n:20000,
      391 +  kf:[[213,14,26,1,0],[215,14,26,1,1],[240,17,28,.85,1],[300,13,25,.6,1],[325,10,22,.5,0]]},
      392 + {id:'q_ma',label:'馬玉崑部 約8,000',side:'qing',flags:['qing'],n:8000,gen:'ma',
      393 +  kf:[[213,16,24,1,0],[215,16,24,1,1],[300,14,20,.8,1],[330,13,18,.75,1],[448,13,18,.7,1],[460,8,8,.55,1],[468,6,6,.5,1],[480,-10,
          +-14,.4,1],[500,-20,-25,.35,0]]},
      394 + {id:'q_song',label:'宋慶部 約7,000',side:'qing',flags:['qing'],n:7000,gen:'song',
      395 +  kf:[[328,11,19,1,0],[330,11,19,1,1],[448,11,19,.8,1],[470,2,4,.6,1],[495,-8,-8,.5,0]]},
      396 + {id:'q_ronglu',label:'榮祿・武衛中軍 約10,000',side:'qing',flags:['qing'],n:10000,gen:'ronglu',
      397 +  kf:[[328,-56,-51.8,1,0],[330,-56,-51.8,1,1],[560,-56,-51.8,.9,1],[580,-57,-51,.7,1],[610,-58,-51,.5,1],[645,-66,-54,.4,1],[660,-
          +70,-55,.4,0]]},
      398 + {id:'b_bj',label:'義和團（北京）約30,000',side:'boxer',flags:['boxer'],n:30000,
      399 +  kf:[[328,-59,-53,1,0],[330,-59,-53,1,1],[560,-59,-52.6,.8,1],[600,-62,-55,.5,1],[625,-66,-57,.4,0]]},
      400 + {id:'u_leg',label:'使館守軍 430＋義勇',side:'ally',flags:['gb','us','fr','jp','it','at','de','ru'],n:430,
      401 +  kf:[[328,-57,-53.2,1,0],[330,-57,-53.2,1,1],[430,-57,-53.2,.55,1],[596,-57,-53.2,.5,1],[620,-57,-53.2,.85,1]]},
      402 + {id:'col_jp',label:'日軍（山口素臣）約10,000',side:'ally',flags:['jp'],n:10000,gen:'yamaguchi',
      403 +  kf:[[430,18,28,1,0],[432,18,28,1,1],[448,13,19,1,1],[468,6,7,.97,1],[490,-4,-8,.95,1],[512,-30,-38,.93,1],[524,-36,-44,.92,1],[5
          +48,-50,-48,.9,1],[562,-55.4,-50.6,.9,1],[585,-56.3,-51,.82,1],[600,-57,-51.5,.8,1]]},
      404 + {id:'col_ru',label:'俄軍（李涅維奇）約4,000',side:'ally',flags:['ru'],n:4000,gen:'linevich',
      405 +  kf:[[430,19,29,1,0],[433,19,29,1,1],[450,14,20,1,1],[470,7,8,.95,1],[492,-3,-7,.93,1],[514,-29,-37,.9,1],[526,-35,-43,.9,1],[549
          +,-50,-49,.88,1],[560,-55.2,-53.5,.85,1],[585,-56.2,-52.8,.78,1],[605,-57,-52.5,.75,1]]},
      406 + {id:'col_gb',label:'英軍（蓋斯利）約3,000',side:'ally',flags:['gb'],n:3000,gen:'gaselee',
      407 +  kf:[[430,17,27,1,0],[434,17,27,1,1],[452,12,18,1,1],[472,5,6,1,1],[494,-5,-9,.97,1],[516,-31,-39,.95,1],[528,-37,-45,.95,1],[550
          +,-51,-50,.93,1],[565,-55.1,-54.9,.9,1],[590,-56.8,-53.5,.88,1],[600,-57,-53.2,.88,1]]},
      408 + {id:'col_us',label:'美軍（沙飛）約2,000',side:'ally',flags:['us'],n:2000,gen:'chaffee',
      409 +  kf:[[430,18.5,27.5,1,0],[435,18.5,27.5,1,1],[455,13,19,1,1],[474,6,7,.97,1],[496,-4,-8,.95,1],[518,-30,-38,.93,1],[530,-36,-44,.
          +93,1],[552,-50.5,-49.5,.9,1],[566,-55.3,-53,.87,1],[588,-56.3,-53,.82,1],[608,-57.5,-52,.8,1]]},
      410 + {id:'col_fx',label:'法・德・義・奧 約1,150',side:'ally',flags:['fr','de','it','at'],n:1150,
      411 +  kf:[[430,17.5,28.5,1,0],[438,17.5,28.5,1,1],[460,12,17,1,1],[480,4,5,1,1],[500,-6,-10,.98,1],[522,-32,-40,.96,1],[534,-37,-45,.9
          +6,1],[556,-51,-49,.94,1],[575,-54,-50,.92,1],[605,-56.5,-51.8,.9,1]]},
      412 + {id:'q_court',label:'兩宮西狩車隊',side:'qing',flags:['qing'],n:1000,
      413 +  kf:[[613,-58,-51.4,1,0],[615,-58,-51.4,1,1],[640,-63,-48.5,1,1],[660,-78,-46,1,1],[679,-92,-44,1,1]]},
      414 +];
      415 +
      416 +/* ============ 事件腳本（旁白字幕・運鏡・特效） ============ */
      417 +/* cam:{pos:[x,y,z], look:[x,z]}  fx: 特效描述符（引擎解譯） */
      418 +const EVENTS=[
      419 + // —— 第一幕 西摩爾遠征 ——
      420 + {t:2,date:'1900.06.10',wx:'heat',tag:'第一幕・西摩爾遠征',title:'聯軍救援縱隊自天津出發',
      421 +  sub:'八國海軍陸戰隊約 2,100 人（英 915・德 540・俄 312・法 158・美 112・日 54・義 40・奧 25/估計）乘火車沿京津鐵路北上救援使館。
          +指揮：英海軍中將 西摩爾【首次登場 6/10】',
      422 +  cam:{pos:[34,26,52],look:[14,22]},fx:[{type:'gen',id:'seymour',at:[18,28]},{type:'train',a:[18,26],b:[-12,-10],dur:22}]},
      423 + {t:28,date:'1900.06.14',wx:'heat',tag:'鐵路破壞',title:'義和團焚站拆軌・列車受阻廊坊',
      424 +  sub:'團民沿線拆毀路軌橋樑，縱隊邊修邊進，補給漸斷。',
      425 +  cam:{pos:[-2,18,8],look:[-12,-10]},fx:[{type:'burn',at:[-12,-9],dur:18},{type:'boxerCharge',from:[-18,-13],to:[-13,-10],n:14,dur
          +:10}]},
      426 + {t:40,date:'1900.06.18',wx:'heat',tag:'廊坊之戰',title:'甘軍與義和團猛攻聯軍列車',
      427 +  sub:'董福祥甘軍【首次登場 6/18】會同團民數千撲擊；聯軍以速射槍火力擊退，然北進無望。聶士成武衛前軍當道於落垡一線。',
      428 +  cam:{pos:[-22,14,2],look:[-12,-9]},fx:[{type:'gen',id:'dong',at:[-15,-11]},{type:'gen',id:'nie',at:[-6,-4]},{type:'mg',from:[-12
          +,-10],to:[-15,-12],dur:12},{type:'boxerCharge',from:[-17,-14],to:[-13,-11],n:20,dur:12},{type:'arty',from:[-6,-4],to:[-11,-9],dur:
          +10,shells:6}]},
      429 + {t:62,date:'1900.06.19',wx:'heat',tag:'撤退',title:'西摩爾棄車沿北運河南撤',
      430 +  sub:'鐵路前後俱斷，縱隊奪民船載傷員，沿河且戰且走。',
      431 +  cam:{pos:[8,22,14],look:[0,0]},fx:[{type:'boats',path:'beiyun',rev:1,dur:24}]},
      432 + {t:85,date:'1900.06.22',wx:'heat',tag:'西沽武庫',title:'奪佔西沽武庫據守待援',
      433 +  sub:'縱隊傷亡日增，攻取清軍西沽武庫，獲糧彈固守。',
      434 +  cam:{pos:[24,16,32],look:[14,22]},fx:[{type:'arty',from:[12,24],to:[14,22],dur:8,shells:5},{type:'boom',at:[14,22],n:3}]},
      435 + {t:105,date:'1900.06.26',wx:'heat',tag:'遠征失敗',title:'援軍接應・縱隊敗還天津',
      436 +  sub:'傷亡約 300 人。鐵路北上之路證明不通——聯軍改採「先取大沽、再奪天津」之策。',
      437 +  cam:{pos:[34,24,46],look:[18,28]},fx:[{type:'toast',msg:'西摩爾遠征失敗，退回天津'}]},
      438 + // —— 第二幕 大沽口 ——
      439 + {t:122,date:'1900.06.15',wx:'heat',tag:'第二幕・大沽口之戰',title:'聯軍艦隊集結渤海灣・海河口外',
      440 +  sub:'各國軍艦泊大沽口外淺海；砲艦溯海河抵砲台側後。守將：直隸提督 羅榮光【首次登場 6/17】。',
      441 +  cam:{pos:[88,30,86],look:[60,58]},fx:[{type:'gen',id:'luo',at:[58,57]}]},
      442 + {t:140,date:'1900.06.16',wx:'heat',tag:'最後通牒',title:'聯軍限令凌晨兩時前交出砲台',
      443 +  sub:'羅榮光斷然拒絕：「人在大沽在，地失血祭天。」（美艦 Monocacy 未參與翌日砲擊。）',
      444 +  cam:{pos:[72,18,74],look:[58,57]},fx:[]},
      445 + {t:152,date:'1900.06.17 02:00',wx:'night',tag:'砲戰',title:'大沽砲台先發制人・艦砲對轟',
      446 +  sub:'清軍克虜伯岸砲與英俄德法日砲艦激戰近六小時，數艦中彈。',
      447 +  cam:{pos:[76,22,70],look:[59,58]},fx:[{type:'naval',dur:26},{type:'fortfire',dur:26},{type:'flash'}]},
      448 + {t:180,date:'1900.06.17 黎明',wx:'heat',tag:'砲台陷落',title:'聯軍陸戰隊強襲・四座砲台俱失',
      449 +  sub:'彈藥庫殉爆，羅榮光戰後憂憤而死。渤海門戶洞開，聯軍可自塘沽源源登陸。',
      450 +  cam:{pos:[66,14,64],look:[58,57]},fx:[{type:'boom',at:[58,57],n:6,big:1},{type:'boom',at:[60,58.5],n:4,big:1},{type:'flash'},{ty
          +pe:'capture',site:'dagu'}]},
      451 + {t:200,date:'1900.06下旬',wx:'heat',tag:'登陸',title:'聯軍援兵沿海河・鐵路湧向天津',
      452 +  sub:'艦隊以海河行運補，砲艦火力支援沿岸推進。',
      453 +  cam:{pos:[52,28,62],look:[36,42]},fx:[{type:'boats',path:'hai',rev:1,dur:24},{type:'train',a:[48,50],b:[20,30],dur:18}]},
      454 + // —— 第三幕 天津 ——
      455 + {t:218,date:'1900.06.17–7.初',wx:'heat',tag:'第三幕・天津之戰',title:'清軍與義和團圍攻天津租界',
      456 +  sub:'聶士成武衛前軍以野砲日夜轟擊紫竹林租界；團民蜂擁突擊。',
      457 +  cam:{pos:[34,18,44],look:[18,28]},fx:[{type:'arty',from:[13,25],to:[20,30],dur:20,shells:14},{type:'boxerCharge',from:[14,26],to
          +:[19,29],n:18,dur:14}]},
      458 + {t:240,date:'1900.06.23',wx:'heat',tag:'租界解圍',title:'聯軍自大沽馳援突入租界',
      459 +  sub:'俄、英、美等援軍沿鐵路抵達，租界轉危為安，攻守易勢。',
      460 +  cam:{pos:[30,16,40],look:[20,30]},fx:[{type:'mg',from:[20,30],to:[15,26],dur:10}]},
      461 + {t:258,date:'1900.07.06–09',wx:'heat',tag:'八里台血戰',title:'聶士成督隊死戰八里台',
      462 +  sub:'武衛前軍為清軍最精銳之西式新軍，持毛瑟槍與聯軍鏖戰於城南。',
      463 +  cam:{pos:[22,12,40],look:[14,31]},fx:[{type:'mg',from:[18,33],to:[14,31],dur:14},{type:'arty',from:[19,34],to:[14,31],dur:14,she
          +lls:10},{type:'arty',from:[13,29],to:[18,33],dur:12,shells:6}]},
      464 + {t:272,date:'1900.07.09',wx:'heat',tag:'名將殞落',title:'聶士成兩腿俱斷・力戰殉國',
      465 +  sub:'「臣身已許國」——聶士成中砲陣亡，武衛前軍潰散。清軍喪失最能戰之野戰軍。',
      466 +  cam:{pos:[18,8,37],look:[14,31]},fx:[{type:'boom',at:[14,31],n:3},{type:'kia',id:'nie',at:[14,31]},{type:'flash'}]},
      467 + {t:295,date:'1900.07.13',wx:'heat',tag:'總攻',title:'聯軍約 6,800 人總攻天津城',
      468 +  sub:'日軍主攻南門，工兵爆破城門；俄軍攻東。城頭砲火竟夜不息。',
      469 +  cam:{pos:[28,16,42],look:[16,26]},fx:[{type:'arty',from:[20,31],to:[16,26],dur:18,shells:16},{type:'mg',from:[19,30],to:[16,27],
          +dur:18},{type:'boom',at:[16,26],n:5}]},
      470 + {t:315,date:'1900.07.14',wx:'heat',tag:'天津陷落',title:'城破——華北第一大商埠易手',
      471 +  sub:'聯軍入城後縱掠三日。至此自大沽至天津之走廊全通，進京之路敞開。',
      472 +  cam:{pos:[30,22,46],look:[17,27]},fx:[{type:'flash'},{type:'capture',site:'tianjin'},{type:'boom',at:[16,26],n:4,big:1}]},
      473 + // —— 第四幕 使館之圍 ——
      474 + {t:332,date:'1900.06.20 起',wx:'heat',tag:'第四幕・使館區之圍',title:'東交民巷被圍——五十五日圍城戰啟',
      475 +  sub:'德使克林德被殺翌日，清廷對萬國宣戰。榮祿武衛中軍【首次登場 6/20】與甘軍、團民圍攻使館區；守者各國衛兵僅 430 餘人。',
      476 +  cam:{pos:[-50,9,-46],look:[-57,-53.2]},fx:[{type:'gen',id:'ronglu',at:[-56,-51.8]},{type:'arty',from:[-56,-51.5],to:[-57,-53],du
          +r:16,shells:8},{type:'siegeRing',at:[-57,-53.2]}]},
      477 + {t:355,date:'1900.06–08',wx:'heat',tag:'西什庫教堂',title:'北堂之圍——樊國梁與三千教民死守',
      478 +  sub:'義和團以地雷、火攻屢撲西什庫教堂；法義衛兵僅四十餘人助守。',
      479 +  cam:{pos:[-64,8,-44],look:[-59.4,-50.6]},fx:[{type:'boxerCharge',from:[-61,-52],to:[-59.6,-50.9],n:16,dur:14},{type:'boom',at:[-
          +59.2,-50.4],n:2}]},
      480 + {t:375,date:'夜',wx:'night',tag:'夜襲・神術',title:'義和團夜襲——「刀槍不入」赴死衝鋒',
      481 +  sub:'團民習神拳、誦咒語，信徒裸身執刀直撲槍口；血肉之軀終不敵速射火器。',
      482 +  cam:{pos:[-62,7,-47],look:[-58.5,-52]},fx:[{type:'ritual',at:[-59.5,-52.6]},{type:'boxerCharge',from:[-59.5,-52.6],to:[-57.4,-53
          +],n:24,dur:16},{type:'mg',from:[-57,-53.2],to:[-58.5,-52.8],dur:16}]},
      483 + {t:395,date:'1900.07 中',wx:'heat',tag:'和戰反覆',title:'朝廷態度搖擺・攻勢時緊時弛',
      484 +  sub:'慈禧時而炮擊、時而送瓜果「慰問」使館；榮祿暗中約束砲火。',
      485 +  cam:{pos:[-52,12,-48],look:[-57.5,-52.5]},fx:[]},
      486 + {t:412,date:'1900.08 初',wx:'heat',tag:'存亡之際',title:'守軍傷亡近半・糧彈將盡',
      487 +  sub:'圍城第 50 日：守軍以馬肉充飢、拆牆磚為壘。北京城內外，皆望天津方向。',
      488 +  cam:{pos:[-54,7,-50],look:[-57,-53.2]},fx:[{type:'arty',from:[-56.4,-51.6],to:[-57,-53.1],dur:12,shells:6}]},
      489 + // —— 第五幕 進軍北京 ——
      490 + {t:432,date:'1900.08.04',wx:'heat',tag:'第五幕・進軍北京',title:'聯軍約二萬自天津誓師北上',
      491 +  sub:'日 約10,000（山口素臣）・俄 約4,000（李涅維奇）・英 約3,000（蓋斯利）・美 約2,000（沙飛）・法 約800・德義奧數百【以上將領皆
          + 7月底–8/4 首次登場/到任；總司令瓦德西尚未到任】',
      492 +  cam:{pos:[36,34,52],look:[10,12]},fx:[{type:'gen',id:'yamaguchi',at:[18,28]},{type:'gen',id:'linevich',at:[19,29]},{type:'gen',i
          +d:'gaselee',at:[17,27]},{type:'gen',id:'chaffee',at:[18.5,27.5]},{type:'boats',path:'beiyun',rev:0,dur:30}]},
      493 + {t:448,date:'1900.08.05',wx:'heat',tag:'北倉之戰',title:'日軍主攻北倉防線',
      494 +  sub:'宋慶、馬玉崑沿北運河設防；日軍砲兵壓制後步兵強突，防線半日即潰。',
      495 +  cam:{pos:[22,14,30],look:[12,18]},fx:[{type:'arty',from:[15,22],to:[12,18],dur:12,shells:14},{type:'mg',from:[13,20],to:[11.5,18
          +.5],dur:10},{type:'boom',at:[12,18],n:4}]},
      496 + {t:468,date:'1900.08.06',wx:'heat',tag:'楊村之戰',title:'英美軍突破楊村・直隸總督裕祿自盡',
      497 +  sub:'酷暑 40°C，聯軍中暑倒斃者眾，仍一日連破兩陣。清野戰軍自此不復成軍。',
      498 +  cam:{pos:[14,16,18],look:[6,6]},fx:[{type:'arty',from:[9,10],to:[6,6],dur:10,shells:10},{type:'boom',at:[6,6],n:3},{type:'heatwa
          +ve'}]},
      499 + {t:490,date:'1900.08.08–11',wx:'rain',tag:'冒雨疾進',title:'驟雨泥濘・沿北運河兼程北上',
      500 +  sub:'八月驟雨，道路成沼；聯軍以民船沿河運糧彈傷員，晝夜兼程。',
      501 +  cam:{pos:[2,24,6],look:[-12,-18]},fx:[{type:'rain'},{type:'boats',path:'beiyun',rev:0,dur:26}]},
      502 + {t:512,date:'1900.08.11',wx:'rain',tag:'通州外圍',title:'李秉衡張家灣兵潰・仰藥自盡',
      503 +  sub:'臨時拼湊之勤王軍一觸即潰；北京最後屏障僅餘通州。',
      504 +  cam:{pos:[-26,14,-30],look:[-34,-42]},fx:[{type:'boom',at:[-32,-40],n:3}]},
      505 + {t:524,date:'1900.08.12',wx:'heat',tag:'通州陷落',title:'通州不戰而下・北京門戶洞開',
      506 +  sub:'聯軍前鋒距北京城僅二十餘公里。各國爭功，約定 8/14 拂曉總攻——俄軍卻於 13 日夜搶先撲城。',
      507 +  cam:{pos:[-28,18,-36],look:[-36,-44]},fx:[{type:'capture',site:'tongzhou'}]},
      508 + {t:545,date:'1900.08.13 夜',wx:'night',tag:'兵臨城下',title:'俄軍夜半搶攻東便門',
      509 +  sub:'守城者：榮祿武衛中軍殘部、甘軍與團民。城頭砲火徹夜，北京城最後一夜。',
      510 +  cam:{pos:[-48,10,-58],look:[-55.4,-53.7]},fx:[{type:'arty',from:[-53,-55],to:[-55.4,-53.7],dur:14,shells:8},{type:'fortfire',at:
          +[-55.6,-53.5],dur:14}]},
      511 + // —— 第六幕 北京陷落 ——
      512 + {t:562,date:'1900.08.14 拂曉',wx:'heat',tag:'第六幕・北京陷落',title:'總攻北京——四路撲城',
      513 +  sub:'日軍攻朝陽門・俄美軍攻東便門・英軍攻廣渠門。城牆各門砲聲如雷。',
      514 +  cam:{pos:[-44,16,-50],look:[-56,-52]},fx:[{type:'arty',from:[-53,-50],to:[-55.8,-50.6],dur:20,shells:12},{type:'arty',from:[-53,
          +-53.5],to:[-55.4,-53.7],dur:20,shells:10},{type:'arty',from:[-52.5,-55],to:[-55.2,-55],dur:20,shells:10},{type:'boom',at:[-55.8,-5
          +0.6],n:5}]},
      515 + {t:580,date:'1900.08.14 午前',wx:'heat',tag:'城牆爭奪',title:'美軍攀城豎旗・日俄血戰城門',
      516 +  sub:'美軍第14步兵團於東便門南側攀上城牆；日軍以工兵連續爆破朝陽門。',
      517 +  cam:{pos:[-50,8,-56],look:[-55.5,-53]},fx:[{type:'mg',from:[-55.3,-53],to:[-56.2,-52.6],dur:14},{type:'boom',at:[-55.8,-50.6],n:
          +4,big:1},{type:'flash'}]},
      518 + {t:596,date:'1900.08.14 午後',wx:'heat',tag:'使館解圍',title:'英軍經水門首入——五十五日之圍告解',
      519 +  sub:'蓋斯利部印度兵自廣渠門循御河水門潛入使館區。圍城 55 日，守軍存歿相擁而泣。',
      520 +  cam:{pos:[-52,7,-57],look:[-57,-53.3]},fx:[{type:'flash'},{type:'capture',site:'legation'},{type:'toast',msg:'使館區解圍（圍城第
          +55日）'}]},
      521 + {t:615,date:'1900.08.15 晨',wx:'heat',tag:'兩宮西狩',title:'慈禧太后挾光緒帝倉皇出逃',
      522 +  sub:'太后著漢服自德勝門出走，經居庸關往太原、西安——帝國中樞棄都而去。',
      523 +  cam:{pos:[-66,14,-44],look:[-63,-48.5]},fx:[{type:'toast',msg:'兩宮出德勝門西行'}]},
      524 + {t:632,date:'1900.08.15',wx:'heat',tag:'砲指宮城',title:'美軍砲轟紫禁城諸門',
      525 +  sub:'美砲兵自正陽門城樓轟擊大清門、午門一線；翌日各國分區佔領北京。',
      526 +  cam:{pos:[-52,10,-46],look:[-58,-51.4]},fx:[{type:'arty',from:[-58,-53.6],to:[-58,-51.8],dur:12,shells:8},{type:'boom',at:[-58,-
          +51.9],n:3}]},
      527 + {t:650,date:'1900.08.16',wx:'heat',tag:'北堂解圍',title:'西什庫教堂之圍同告解除',
      528 +  sub:'日軍與法軍抵北堂。六十六日圍困，堂內死者四百餘人。',
      529 +  cam:{pos:[-64,9,-46],look:[-59.4,-50.6]},fx:[{type:'capture',site:'church'}]},
      530 + {t:664,date:'1900.09–10（尾聲）',wx:'heat',tag:'史實校正・尾聲',title:'瓦德西此刻方才到任',
      531 +  sub:'聯軍總司令瓦德西元帥【首次登場：北京陷落之後】9 月底始抵天津、10/17 進駐紫禁城儀鸞殿——前期各役與他無涉。德東亞軍團 17,000
          +人亦遲至此時抵華。翌年《辛丑條約》，賠款四億五千萬兩。',
      532 +  cam:{pos:[-46,26,-38],look:[-58,-51.5]},fx:[{type:'gen',id:'waldersee',at:[-58.6,-50.2]}]},
      533 +];
      534 +/*__C4__*/
      535  </script>
      536  </body>
      537  </html>

● Update(index.html)
  ⎿  Added 192 lines, removed 1 line
      531    sub:'聯軍總司令瓦德西元帥【首次登場：北京陷落之後】9 月底始抵天津、10/17 進駐紫禁城儀鸞殿——前期各役與他無涉。德東亞軍團 17,000
           人亦遲至此時抵華。翌年《辛丑條約》，賠款四億五千萬兩。',
      532    cam:{pos:[-46,26,-38],look:[-58,-51.5]},fx:[{type:'gen',id:'waldersee',at:[-58.6,-50.2]}]},
      533  ];
      534 -/*__C4__*/
      534 +/* ================= 3D 場景基礎 ================= */
      535 +const stage=document.getElementById('stage');
      536 +const renderer=new THREE.WebGLRenderer({antialias:true});
      537 +renderer.setPixelRatio(Math.min(devicePixelRatio,2));
      538 +renderer.setSize(innerWidth,innerHeight);
      539 +renderer.shadowMap.enabled=true;
      540 +renderer.shadowMap.type=THREE.PCFSoftShadowMap;
      541 +stage.appendChild(renderer.domElement);
      542 +const scene=new THREE.Scene();
      543 +scene.background=new THREE.Color(0x0a0e16);
      544 +scene.fog=new THREE.FogExp2(0x0e1422,0.0032);
      545 +const camera=new THREE.PerspectiveCamera(48,innerWidth/innerHeight,.1,1200);
      546 +camera.position.set(40,90,120);
      547 +
      548 +/* —— 自製軌道相機（拖曳旋轉/滾輪縮放/右鍵平移/雙擊聚焦） —— */
      549 +const orbit={target:new THREE.Vector3(0,0,10),theta:.9,phi:.95,dist:150,
      550 +  minD:6,maxD:340,auto:false};
      551 +function orbitApply(){
      552 +  orbit.phi=Math.max(.12,Math.min(1.45,orbit.phi));
      553 +  orbit.dist=Math.max(orbit.minD,Math.min(orbit.maxD,orbit.dist));
      554 +  const sp=Math.sin(orbit.phi),cp=Math.cos(orbit.phi);
      555 +  camera.position.set(
      556 +    orbit.target.x+orbit.dist*sp*Math.sin(orbit.theta),
      557 +    orbit.target.y+orbit.dist*cp,
      558 +    orbit.target.z+orbit.dist*sp*Math.cos(orbit.theta));
      559 +  camera.lookAt(orbit.target);
      560 +}
      561 +let drag=null;
      562 +stage.addEventListener('contextmenu',e=>e.preventDefault());
      563 +stage.addEventListener('pointerdown',e=>{drag={x:e.clientX,y:e.clientY,btn:e.button};camTween=null;});
      564 +addEventListener('pointerup',()=>drag=null);
      565 +addEventListener('pointermove',e=>{
      566 +  if(!drag)return;
      567 +  const dx=e.clientX-drag.x,dy=e.clientY-drag.y;drag.x=e.clientX;drag.y=e.clientY;
      568 +  if(drag.btn===2||e.shiftKey){
      569 +    const s=orbit.dist*.0016;
      570 +    const fwd=new THREE.Vector3(Math.sin(orbit.theta),0,Math.cos(orbit.theta));
      571 +    const right=new THREE.Vector3(fwd.z,0,-fwd.x);
      572 +    orbit.target.addScaledVector(right,dx*s).addScaledVector(fwd,dy*s);
      573 +  }else{orbit.theta-=dx*.005;orbit.phi-=dy*.004;}
      574 +  orbitApply();
      575 +});
      576 +stage.addEventListener('wheel',e=>{e.preventDefault();camTween=null;
      577 +  orbit.dist*=(1+Math.sign(e.deltaY)*.09);orbitApply();},{passive:false});
      578 +const ray=new THREE.Raycaster();
      579 +stage.addEventListener('dblclick',e=>{
      580 +  ray.setFromCamera({x:e.clientX/innerWidth*2-1,y:-(e.clientY/innerHeight)*2+1},camera);
      581 +  const hit=ray.intersectObject(terrainMesh)[0];
      582 +  if(hit){camTweenTo(hit.point.clone().add(new THREE.Vector3(6,14,10)),hit.point,1.2);}
      583 +});
      584 +addEventListener('resize',()=>{camera.aspect=innerWidth/innerHeight;
      585 +  camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight);});
      586 +
      587 +/* 鏡頭補間（導播運鏡） */
      588 +let camTween=null;
      589 +function camTweenTo(pos,look,dur=3){
      590 +  camTween={p0:camera.position.clone(),p1:pos.clone(),
      591 +    l0:orbit.target.clone(),l1:look.clone(),t:0,dur};
      592 +}
      593 +function camTweenStep(dt){
      594 +  if(!camTween)return;
      595 +  camTween.t+=dt/camTween.dur;
      596 +  const k=camTween.t>=1?1:(1-Math.pow(1-camTween.t,3));
      597 +  const p=camTween.p0.clone().lerp(camTween.p1,k);
      598 +  const l=camTween.l0.clone().lerp(camTween.l1,k);
      599 +  orbit.target.copy(l);
      600 +  orbit.dist=p.distanceTo(l);
      601 +  const d=p.clone().sub(l);
      602 +  orbit.theta=Math.atan2(d.x,d.z);
      603 +  orbit.phi=Math.acos(Math.max(-1,Math.min(1,d.y/orbit.dist)));
      604 +  orbitApply();
      605 +  if(camTween.t>=1)camTween=null;
      606 +}
      607 +
      608 +/* —— 光照（夏日午後 → 夜戰可調） —— */
      609 +const hemi=new THREE.HemisphereLight(0xbfd4ff,0x3a3326,.55);scene.add(hemi);
      610 +const sun=new THREE.DirectionalLight(0xffe8c4,1.25);
      611 +sun.position.set(-80,120,60);sun.castShadow=true;
      612 +sun.shadow.mapSize.set(2048,2048);
      613 +sun.shadow.camera.left=-130;sun.shadow.camera.right=130;
      614 +sun.shadow.camera.top=130;sun.shadow.camera.bottom=-130;sun.shadow.camera.far=400;
      615 +scene.add(sun);
      616 +const moonAmb=new THREE.AmbientLight(0x223355,0);scene.add(moonAmb);
      617 +let nightK=0,nightTarget=0; // 0=晝 1=夜
      618 +function setNight(on){nightTarget=on?1:0;}
      619 +function nightStep(dt){
      620 +  nightK+=(nightTarget-nightK)*Math.min(1,dt*1.5);
      621 +  sun.intensity=1.25*(1-nightK*.92);
      622 +  hemi.intensity=.55*(1-nightK*.8)+.06;
      623 +  moonAmb.intensity=nightK*.5;
      624 +  const day=new THREE.Color(0x0a0e16),nt=new THREE.Color(0x05070d);
      625 +  scene.background.copy(day).lerp(nt,nightK);
      626 +  scene.fog.color.setHex(0x0e1422).lerp(new THREE.Color(0x070a12),nightK);
      627 +}
      628 +
      629 +/* —— 地形（華北平原＋燕山山麓＋渤海灣） —— */
      630 +const W=300,H=240,SEG=150;
      631 +function landH(x,z){
      632 +  // 海岸線：東南方向入海
      633 +  const coast=(x-58)+(z-50)*.55;
      634 +  let h=1.6-Math.max(0,coast)*.16;          // 平原向海緩降
      635 +  h+=Math.exp(-((x+85)**2+(z+25)**2)/2600)*9;   // 西山
      636 +  h+=Math.exp(-((x+40)**2+(z+85)**2)/3000)*11;  // 燕山（北）
      637 +  h+=Math.exp(-((x+95)**2+(z+70)**2)/2200)*13;  // 西北高地
      638 +  h+=Math.sin(x*.21)*Math.cos(z*.19)*.28;       // 微起伏
      639 +  if(coast>4)h=Math.min(h,-1.2-(coast-4)*.05);  // 海床
      640 +  return h;
      641 +}
      642 +const terraGeo=new THREE.PlaneGeometry(W,H,SEG,SEG);
      643 +terraGeo.rotateX(-Math.PI/2);
      644 +{
      645 +  const pos=terraGeo.attributes.position;
      646 +  const col=[];const c=new THREE.Color();
      647 +  for(let i=0;i<pos.count;i++){
      648 +    const x=pos.getX(i),z=pos.getZ(i);
      649 +    const h=landH(x,z);pos.setY(i,h);
      650 +    if(h<0)c.setHex(0x143049);
      651 +    else if(h<.6)c.setHex(0x97a06a).lerp(new THREE.Color(0xb8a978),.4); // 海濱鹽鹼地
      652 +    else if(h<3)c.setHex(0x7c8f56).lerp(new THREE.Color(0x9aa468),(h)/3); // 平原農地
      653 +    else if(h<7)c.setHex(0x6e7350);
      654 +    else c.setHex(0x5d5a4c).lerp(new THREE.Color(0x8a8478),(h-7)/8); // 山地
      655 +    // 夏季色調烘焙
      656 +    c.multiplyScalar(.92+Math.sin(x*1.3+z*.7)*.05);
      657 +    col.push(c.r,c.g,c.b);
      658 +  }
      659 +  terraGeo.setAttribute('color',new THREE.Float32BufferAttribute(col,3));
      660 +  terraGeo.computeVertexNormals();
      661 +}
      662 +const terrainMesh=new THREE.Mesh(terraGeo,
      663 +  new THREE.MeshLambertMaterial({vertexColors:true}));
      664 +terrainMesh.receiveShadow=true;scene.add(terrainMesh);
      665 +const groundY=(x,z)=>Math.max(landH(x,z),.05);
      666 +
      667 +/* —— 渤海灣（動態海面） —— */
      668 +const seaGeo=new THREE.PlaneGeometry(W,H,60,48);seaGeo.rotateX(-Math.PI/2);
      669 +const seaMat=new THREE.MeshPhongMaterial({color:0x16395c,transparent:true,opacity:.88,
      670 +  shininess:90,specular:0x88aacc});
      671 +const sea=new THREE.Mesh(seaGeo,seaMat);sea.position.y=0;scene.add(sea);
      672 +const seaPos0=seaGeo.attributes.position.array.slice();
      673 +function seaStep(t){
      674 +  const p=seaGeo.attributes.position;
      675 +  for(let i=0;i<p.count;i++){
      676 +    const x=seaPos0[i*3],z=seaPos0[i*3+2];
      677 +    p.setY(i,Math.sin(x*.18+t*1.1)*.16+Math.cos(z*.15+t*.8)*.14);
      678 +  }
      679 +  p.needsUpdate=true;seaGeo.computeVertexNormals();
      680 +}
      681 +
      682 +/* —— 河流（海河・北運河・通惠河） —— */
      683 +function buildRiver(pts,w,name,namePos){
      684 +  const curve=new THREE.CatmullRomCurve3(pts.map(p=>new THREE.Vector3(p[0],0,p[1])));
      685 +  const n=120,geo=new THREE.PlaneGeometry(1,1,n,1);
      686 +  const arr=geo.attributes.position;
      687 +  for(let i=0;i<=n;i++){
      688 +    const u=i/n,pt=curve.getPoint(u),tg=curve.getTangent(u);
      689 +    const nx=-tg.z,nz=tg.x;
      690 +    const y=groundY(pt.x,pt.z)+.12;
      691 +    arr.setXYZ(i*2,pt.x+nx*w/2,y,pt.z+nz*w/2);
      692 +    arr.setXYZ(i*2+1,pt.x-nx*w/2,y,pt.z-nz*w/2);
      693 +  }
      694 +  geo.computeVertexNormals();
      695 +  const m=new THREE.Mesh(geo,new THREE.MeshPhongMaterial({color:0x2c5f8a,
      696 +    shininess:120,specular:0x99bbdd,transparent:true,opacity:.92}));
      697 +  scene.add(m);
      698 +  if(name)addLabel(name,namePos[0],namePos[1],{size:13,color:'#9fc8e8',italic:1});
      699 +  return curve;
      700 +}
      701 +const curveHai=buildRiver(RIVER_HAI,2.6,'海河',[40,46]);
      702 +const curveBeiyun=buildRiver(RIVER_BEIYUN,2.0,'北運河',[-4,-3]);
      703 +buildRiver(RIVER_TONGHUI,1.2,'通惠河',[-46,-46]);
      704 +const RIVCURVES={hai:curveHai,beiyun:curveBeiyun};
      705 +
      706 +/* —— 京津鐵路 —— */
      707 +const railCurve=new THREE.CatmullRomCurve3(RAIL.map(p=>new THREE.Vector3(p[0],0,p[1])));
      708 +{
      709 +  const n=160,geo=new THREE.PlaneGeometry(1,1,n,1),arr=geo.attributes.position;
      710 +  for(let i=0;i<=n;i++){
      711 +    const u=i/n,pt=railCurve.getPoint(u),tg=railCurve.getTangent(u);
      712 +    const nx=-tg.z,nz=tg.x,y=groundY(pt.x,pt.z)+.16;
      713 +    arr.setXYZ(i*2,pt.x+nx*.45,y,pt.z+nz*.45);
      714 +    arr.setXYZ(i*2+1,pt.x-nx*.45,y,pt.z-nz*.45);
      715 +  }
      716 +  const cv=document.createElement('canvas');cv.width=64;cv.height=8;
      717 +  const g=cv.getContext('2d');g.fillStyle='#3a342c';g.fillRect(0,0,64,8);
      718 +  g.fillStyle='#191613';for(let i=0;i<8;i++)g.fillRect(i*8,0,3.5,8);
      719 +  g.fillStyle='#8c8278';g.fillRect(0,1,64,1.2);g.fillRect(0,5.6,64,1.2);
      720 +  const tx=new THREE.CanvasTexture(cv);tx.wrapS=THREE.RepeatWrapping;tx.repeat.x=60;
      721 +  geo.computeVertexNormals();
      722 +  scene.add(new THREE.Mesh(geo,new THREE.MeshLambertMaterial({map:tx})));
      723 +  addLabel('京津鐵路',-26,-18,{size:13,color:'#d8c9a8',italic:1});
      724 +}
      725 +/*__C5__*/
      726  </script>
      727  </body>
      728  </html>

● Update(index.html)
  ⎿  Added 292 lines, removed 1 line
       722    scene.add(new THREE.Mesh(geo,new THREE.MeshLambertMaterial({map:tx})));
       723    addLabel('京津鐵路',-26,-18,{size:13,color:'#d8c9a8',italic:1});
       724  }
       725 -/*__C5__*/
       725 +/* ================= 文字標籤（Sprite） ================= */
       726 +function makeTextCanvas(text,o={}){
       727 +  const size=o.size||15,pad=10;
       728 +  const c=document.createElement('canvas'),g=c.getContext('2d');
       729 +  const f=`${o.bold?'700':'500'} ${size*4}px "Noto Serif TC",serif`;
       730 +  g.font=f;const w=g.measureText(text).width;
       731 +  c.width=w+pad*8;c.height=size*4+pad*6;
       732 +  g.font=f;g.textAlign='center';g.textBaseline='middle';
       733 +  if(o.bg){g.fillStyle=o.bg;g.fillRect(0,0,c.width,c.height);}
       734 +  g.shadowColor='rgba(0,0,0,.95)';g.shadowBlur=10;
       735 +  if(o.italic)g.setTransform(1,0,-.18,1,c.width/2*.18,0);
       736 +  g.fillStyle=o.color||'#e9ddc0';
       737 +  g.fillText(text,c.width/2,c.height/2);
       738 +  return c;
       739 +}
       740 +function addLabel(text,x,z,o={}){
       741 +  const c=makeTextCanvas(text,o);
       742 +  const tex=new THREE.CanvasTexture(c);tex.minFilter=THREE.LinearFilter;
       743 +  const sp=new THREE.Sprite(new THREE.SpriteMaterial({map:tex,transparent:true,
       744 +    depthTest:o.depth!==false}));
       745 +  const k=(o.size||15)*.07;
       746 +  sp.scale.set(c.width/c.height*k,k,1);
       747 +  sp.position.set(x,groundY(x,z)+(o.h!=null?o.h:2.2),z);
       748 +  scene.add(sp);return sp;
       749 +}
       750 +
       751 +/* ================= 旗幟 ================= */
       752 +const flagTexCache={};
       753 +function flagTex(key){
       754 +  if(!flagTexCache[key]){
       755 +    const t=new THREE.CanvasTexture(makeFlagCanvas(key));
       756 +    t.minFilter=THREE.LinearFilter;flagTexCache[key]=t;
       757 +  }return flagTexCache[key];
       758 +}
       759 +const wavingFlags=[];
       760 +function makeFlag(key,h=2.6,w=1.5){
       761 +  const grp=new THREE.Group();
       762 +  const pole=new THREE.Mesh(new THREE.CylinderGeometry(.045,.045,h,5),
       763 +    new THREE.MeshLambertMaterial({color:0x9a8866}));
       764 +  pole.position.y=h/2;grp.add(pole);
       765 +  const geo=new THREE.PlaneGeometry(w,w*.62,8,3);
       766 +  const m=new THREE.Mesh(geo,new THREE.MeshLambertMaterial({map:flagTex(key),
       767 +    side:THREE.DoubleSide}));
       768 +  m.position.set(w/2+.05,h-w*.33,0);grp.add(m);
       769 +  wavingFlags.push({geo,phase:Math.random()*9});
       770 +  return grp;
       771 +}
       772 +function flagsStep(t){
       773 +  for(const f of wavingFlags){
       774 +    const p=f.geo.attributes.position;
       775 +    for(let i=0;i<p.count;i++){
       776 +      const x=p.getX(i);
       777 +      p.setZ(i,Math.sin(x*2.4+t*5+f.phase)*.09*(x+.75));
       778 +    }
       779 +    p.needsUpdate=true;
       780 +  }
       781 +}
       782 +
       783 +/* ================= 城市建築 ================= */
       784 +const matWall=new THREE.MeshLambertMaterial({color:0x6e6257});
       785 +const matWallDark=new THREE.MeshLambertMaterial({color:0x4f463d});
       786 +const matRoofQ=new THREE.MeshLambertMaterial({color:0x3f4c63});
       787 +const matRed=new THREE.MeshLambertMaterial({color:0x8e2f23});
       788 +const matGold=new THREE.MeshLambertMaterial({color:0xc9a23a});
       789 +const matEuro=new THREE.MeshLambertMaterial({color:0xb9ab92});
       790 +function box(w,h,d,mat,x,z,y){
       791 +  const m=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),mat);
       792 +  m.position.set(x,(y!=null?y:groundY(x,z))+h/2,z);
       793 +  m.castShadow=true;m.receiveShadow=true;scene.add(m);return m;
       794 +}
       795 +function townCluster(x,z,n,spread,mat,roof){
       796 +  for(let i=0;i<n;i++){
       797 +    const a=Math.random()*6.28,r=Math.random()*spread;
       798 +    const bx=x+Math.cos(a)*r,bz=z+Math.sin(a)*r;
       799 +    const h=.3+Math.random()*.5;
       800 +    box(.6+Math.random()*.7,h,.5+Math.random()*.6,mat||matWall,bx,bz);
       801 +  }
       802 +}
       803 +function walledTown(x,z,half,name,labelSize=15){
       804 +  const y=groundY(x,z);
       805 +  [[0,-1],[0,1],[-1,0],[1,0]].forEach(d=>{
       806 +    box(d[0]?.5:half*2, .9, d[0]?half*2:.5, matWallDark, x+d[0]*half, z+d[1]*half, y);
       807 +  });
       808 +  townCluster(x,z,14,half*.7,matWall);
       809 +  if(name)addLabel(name,x,z-half-1.2,{size:labelSize,bold:1,color:'#f3e9cd',h:3});
       810 +}
       811 +
       812 +/* —— 北京城 —— */
       813 +(function buildBeijing(){
       814 +  const y=groundY(BJ.cx,BJ.cz),h=BJ.half;
       815 +  // 內城牆
       816 +  [[0,-1],[0,1],[-1,0],[1,0]].forEach(d=>{
       817 +    box(d[0]?.7:h*2+.7,1.5,d[0]?h*2+.7:.7,matWallDark,BJ.cx+d[0]*h,BJ.cz+d[1]*h,y);
       818 +  });
       819 +  // 外城牆（南）
       820 +  const ocx=(BJ.outX0+BJ.outX1)/2,ocz=(BJ.outZ0+BJ.outZ1)/2;
       821 +  const ow=(BJ.outX1-BJ.outX0)/2,oh=(BJ.outZ1-BJ.outZ0)/2;
       822 +  box(ow*2+.6,1.1,.6,matWallDark,ocx,BJ.outZ1,y);
       823 +  box(.6,1.1,oh*2,matWallDark,BJ.outX0,ocz,y);
       824 +  box(.6,1.1,oh*2,matWallDark,BJ.outX1,ocz,y);
       825 +  // 城門樓＋門名
       826 +  GATES.forEach(g=>{
       827 +    const t=box(g.small?.5:.9,g.small?1.2:2.3,g.small?.5:.9,matRed,g.p[0],g.p[1]);
       828 +    box(g.small?.6:1.1,.3,g.small?.6:1.1,matRoofQ,g.p[0],g.p[1],t.position.y+ (g.small?.55:1.1));
       829 +    addLabel(g.n,g.p[0],g.p[1],{size:g.small?10:12,color:'#ffd9a0',h:g.small?2.4:3.6});
       830 +  });
       831 +  // 紫禁城
       832 +  box(1.7,.8,1.3,matRed,P.forbidden[0],P.forbidden[1]);
       833 +  box(1.2,.5,.9,matGold,P.forbidden[0],P.forbidden[1],y+.8);
       834 +  box(.7,.45,.55,matGold,P.forbidden[0],P.forbidden[1],y+1.3);
       835 +  addLabel('紫禁城',P.forbidden[0],P.forbidden[1],{size:15,bold:1,color:'#ffd75e',h:4.2});
       836 +  // 東交民巷使館區
       837 +  box(1.5,.5,.8,matEuro,P.legation[0],P.legation[1]);
       838 +  for(let i=0;i<6;i++)box(.35,.45+Math.random()*.3,.3,matEuro,
       839 +    P.legation[0]-.7+Math.random()*1.4,P.legation[1]-.4+Math.random()*.7);
       840 +  addLabel('東交民巷使館區',P.legation[0],P.legation[1]+.2,{size:12,bold:1,color:'#9fd0ff',h:2.6});
       841 +  // 西什庫教堂（北堂）
       842 +  box(.55,1.5,.9,new THREE.MeshLambertMaterial({color:0xd9d4c8}),P.church[0],P.church[1]);
       843 +  box(.18,2.3,.18,new THREE.MeshLambertMaterial({color:0xcfc9bb}),P.church[0]-.2,P.church[1]-.35);
       844 +  box(.18,2.3,.18,new THREE.MeshLambertMaterial({color:0xcfc9bb}),P.church[0]+.2,P.church[1]-.35);
       845 +  addLabel('西什庫教堂',P.church[0],P.church[1],{size:11,color:'#cfe3ff',h:3.4});
       846 +  townCluster(BJ.cx-.8,BJ.cz+.8,26,1.6,matWall);
       847 +  townCluster(ocx,ocz,12,1.4,matWall);
       848 +  addLabel('北 京',BJ.cx,BJ.cz-h-1.6,{size:24,bold:1,color:'#f6e8b8',h:4.5});
       849 +})();
       850 +
       851 +/* —— 天津・其他城鎮 —— */
       852 +walledTown(16,26,1.7,'天 津',19);
       853 +(function(){ // 紫竹林租界（城東南沿河）
       854 +  for(let i=0;i<10;i++)box(.5,.5+Math.random()*.5,.4,matEuro,19.4+Math.random()*1.6,29+Math.random()*1.8);
       855 +  addLabel('天津租界（紫竹林）',20.4,30.4,{size:11.5,color:'#9fd0ff',h:2.6});
       856 +})();
       857 +walledTown(-36,-44,1.1,'通 州',15);
       858 +(function(){townCluster(-12,-10,8,1.1,matWall);
       859 +  box(1.3,.5,.5,matEuro,-12,-9.3);
       860 +  addLabel('廊坊（車站）',-12,-10,{size:13,bold:1,h:2.8});})();
       861 +townCluster(6,6,7,.9,matWall);addLabel('楊村',6,6,{size:12,h:2.4});
       862 +townCluster(13,18,7,.9,matWall);addLabel('北倉',13,18,{size:12,h:2.4});
       863 +townCluster(48,50,8,1,matWall);addLabel('塘沽',48,50,{size:12,h:2.4});
       864 +addLabel('西沽武庫',14,22,{size:10.5,color:'#c8b88f',h:2});
       865 +addLabel('渤 海 灣',86,72,{size:22,color:'#7fb3d8',italic:1,h:1.5});
       866 +addLabel('海河口',63,59,{size:11,color:'#9fc8e8',h:2});
       867 +
       868 +/* —— 大沽砲台（南北四座） —— */
       869 +const fortMeshes=[];
       870 +const FORTS=[[57.4,55.6,'北砲台'],[59.2,56.4,'北副台'],[57.8,58.6,'南砲台'],[59.8,59.4,'南副台']];
       871 +FORTS.forEach(f=>{
       872 +  const y=groundY(f[0],f[1]);
       873 +  const mound=new THREE.Mesh(new THREE.CylinderGeometry(1.5,2.1,1,6),
       874 +    new THREE.MeshLambertMaterial({color:0x8a7a58}));
       875 +  mound.position.set(f[0],y+.5,f[1]);mound.castShadow=true;scene.add(mound);
       876 +  const gun=new THREE.Mesh(new THREE.CylinderGeometry(.09,.13,1.6,6),matWallDark);
       877 +  gun.rotation.z=Math.PI/2.5;gun.rotation.y=Math.PI/4;
       878 +  gun.position.set(f[0]+.3,y+1.25,f[1]+.3);scene.add(gun);
       879 +  const fl=makeFlag('qing',2.4,1.2);fl.position.set(f[0]-.6,y+1,f[1]-.6);scene.add(fl);
       880 +  fortMeshes.push({flag:fl,p:f});
       881 +});
       882 +addLabel('大沽砲台',58.6,57.4,{size:14,bold:1,color:'#ffcf9a',h:4});
       883 +
       884 +/* —— 聯軍艦隊（渤海灣） —— */
       885 +const ships=[];
       886 +function makeShip(natKey,x,z,big){
       887 +  const g=new THREE.Group();
       888 +  const hull=new THREE.Mesh(new THREE.BoxGeometry(big?3.2:2.2,.55,big?1:.7),
       889 +    new THREE.MeshLambertMaterial({color:0x37404e}));
       890 +  hull.position.y=.32;g.add(hull);
       891 +  const sup=new THREE.Mesh(new THREE.BoxGeometry(big?1.2:.8,.45,.5),
       892 +    new THREE.MeshLambertMaterial({color:0x57606e}));
       893 +  sup.position.y=.78;g.add(sup);
       894 +  [-(big?1:.7),(big?1:.7)].forEach(dx=>{
       895 +    const fun=new THREE.Mesh(new THREE.CylinderGeometry(.1,.12,.7,6),
       896 +      new THREE.MeshLambertMaterial({color:0x23262c}));
       897 +    fun.position.set(dx*.4,1.05,0);g.add(fun);
       898 +  });
       899 +  const gun=new THREE.Mesh(new THREE.CylinderGeometry(.05,.07,1.1,5),matWallDark);
       900 +  gun.rotation.z=Math.PI/2.2;gun.position.set(big?1.2:.8,.72,0);g.add(gun);
       901 +  const fl=makeFlag(natKey,1.7,.9);fl.position.set(-(big?1.4:1),0.5,0);g.add(fl);
       902 +  g.position.set(x,0,z);g.rotation.y=Math.random()*.8-2;
       903 +  scene.add(g);
       904 +  const s={grp:g,nat:natKey,x,z,bob:Math.random()*9};
       905 +  ships.push(s);return s;
       906 +}
       907 +[['gb',74,63,1],['ru',77,66,1],['de',73,68,1],['fr',79,62,0],['jp',76,60,1],
       908 + ['it',81,65,0],['at',80,69,0],['us',84,63,1],['gb',70,65,0],['ru',72,61,0]]
       909 + .forEach(s=>makeShip(s[0],s[1],s[2],s[3]));
       910 +/* 溯河砲艦三艘 */
       911 +const gunboats=[makeShip('gb',64,60.5,0),makeShip('ru',62.5,59.2,0),makeShip('de',65.5,61.8,0)];
       912 +addLabel('聯軍艦隊',78,64,{size:13,color:'#9fc8e8',h:3.5});
       913 +function shipsStep(t){
       914 +  for(const s of ships){
       915 +    s.grp.position.y=Math.sin(t*1.3+s.bob)*.09;
       916 +    s.grp.rotation.x=Math.sin(t*.9+s.bob)*.025;
       917 +    s.grp.rotation.z=Math.cos(t*1.1+s.bob)*.03;
       918 +  }
       919 +}
       920 +
       921 +/* ================= 軍勢單位（士兵方陣＋國旗＋戰力條） ================= */
       922 +const SIDE_BASE={ally:0x2c5fb0,qing:0xc79a12,boxer:0xa32a20};
       923 +const SIDE_SOLDIER={ally:0x3d7dd8,qing:0xe8b820,boxer:0xc43a2e};
       924 +const unitObjs=[];
       925 +function buildUnit(u){
       926 +  const g=new THREE.Group();
       927 +  const scale=Math.min(2.2,.8+Math.log10(u.n)/2.4);
       928 +  // 底盤光環
       929 +  const ring=new THREE.Mesh(new THREE.RingGeometry(scale*.85,scale*1.05,28),
       930 +    new THREE.MeshBasicMaterial({color:SIDE_SOLDIER[u.side],transparent:true,
       931 +      opacity:.55,side:THREE.DoubleSide}));
       932 +  ring.rotation.x=-Math.PI/2;ring.position.y=.06;g.add(ring);
       933 +  const disc=new THREE.Mesh(new THREE.CircleGeometry(scale*.82,24),
       934 +    new THREE.MeshBasicMaterial({color:SIDE_BASE[u.side],transparent:true,opacity:.3}));
       935 +  disc.rotation.x=-Math.PI/2;disc.position.y=.05;g.add(disc);
       936 +  // 士兵小方塊（方陣）
       937 +  const rows=u.n>15000?5:u.n>4000?4:3;
       938 +  const sgeo=new THREE.BoxGeometry(.16,.34,.16);
       939 +  const smat=new THREE.MeshLambertMaterial({color:SIDE_SOLDIER[u.side]});
       940 +  const soldiers=[];
       941 +  for(let r=0;r<rows;r++)for(let cIdx=0;cIdx<rows;cIdx++){
       942 +    const s=new THREE.Mesh(sgeo,smat);
       943 +    s.position.set((cIdx-(rows-1)/2)*.34*scale*.7,.22,(r-(rows-1)/2)*.3*scale*.7);
       944 +    s.castShadow=true;g.add(s);soldiers.push(s);
       945 +  }
       946 +  // 國旗（每國一面，清楚識別國別）
       947 +  (u.flags||[]).slice(0,8).forEach((f,i)=>{
       948 +    const fl=makeFlag(f,2.1+(i%2)*.4,1.05);
       949 +    const a=i/Math.max(1,(u.flags.length))*6.283;
       950 +    fl.position.set(Math.cos(a)*scale*.75,0,Math.sin(a)*scale*.75);
       951 +    g.add(fl);
       952 +  });
       953 +  // 戰力／士氣條（canvas sprite）
       954 +  const bc=document.createElement('canvas');bc.width=160;bc.height=64;
       955 +  const btex=new THREE.CanvasTexture(bc);btex.minFilter=THREE.LinearFilter;
       956 +  const bar=new THREE.Sprite(new THREE.SpriteMaterial({map:btex,transparent:true,depthTest:false}));
       957 +  bar.scale.set(3.6,1.45,1);bar.position.y=3.4+scale*.5;g.add(bar);
       958 +  // 名稱標籤
       959 +  const lc=makeTextCanvas(u.label,{size:12,bold:1,color:'#fff',
       960 +    bg:u.side==='ally'?'rgba(20,50,110,.72)':u.side==='qing'?'rgba(110,80,5,.72)':'rgba(120,25,15,.72)'});
       961 +  const ltex=new THREE.CanvasTexture(lc);ltex.minFilter=THREE.LinearFilter;
       962 +  const lab=new THREE.Sprite(new THREE.SpriteMaterial({map:ltex,transparent:true,depthTest:false}));
       963 +  const lk=.85;lab.scale.set(lc.width/lc.height*lk,lk,1);
       964 +  lab.position.y=4.6+scale*.5;g.add(lab);
       965 +  scene.add(g);
       966 +  const o={u,g,bar,bc,btex,lastHp:-1,soldiers,ring,visK:0};
       967 +  unitObjs.push(o);return o;
       968 +}
       969 +function drawUnitBar(o,hp){
       970 +  const g=o.bc.getContext('2d');g.clearRect(0,0,160,64);
       971 +  g.fillStyle='rgba(5,8,14,.7)';g.fillRect(10,18,140,28);
       972 +  g.strokeStyle='rgba(233,221,192,.5)';g.strokeRect(10,18,140,28);
       973 +  const col=hp>.6?'#5dd06a':hp>.35?'#e8b820':'#e0492f';
       974 +  g.fillStyle=col;g.fillRect(13,22,134*Math.max(0,hp),9);
       975 +  g.fillStyle='rgba(255,255,255,.25)';g.fillRect(13,33,134,8);
       976 +  g.fillStyle='#8fb8e8';g.fillRect(13,33,134*Math.max(0,Math.min(1,hp*1.15)),8); // 士氣
       977 +  g.font='700 15px "Noto Serif TC"';g.fillStyle='#fff';g.textAlign='left';
       978 +  g.fillText('兵力',14,14);g.fillStyle='#9fc8e8';g.fillText('士氣',60,14);
       979 +  g.fillStyle=col;g.textAlign='right';
       980 +  g.fillText(Math.round(o.u.n*Math.max(0,hp)).toLocaleString(),150,14);
       981 +  o.btex.needsUpdate=true;
       982 +}
       983 +UNITS.forEach(buildUnit);
       984 +
       985 +/* 將領標記（首次登場日期標示・陣亡標記） */
       986 +const genMarkers={};
       987 +function spawnGeneral(id,at,kia){
       988 +  let m=genMarkers[id];
       989 +  const G=GENERALS[id];if(!G)return;
       990 +  if(m){m.grp.position.set(at[0],groundY(at[0],at[1]),at[1]);if(kia)genKia(m,G);return;}
       991 +  const grp=new THREE.Group();
       992 +  const pin=new THREE.Mesh(new THREE.ConeGeometry(.3,1,4),
       993 +    new THREE.MeshBasicMaterial({color:G.side==='ally'?0x6fb1ff:0xffd75e}));
       994 +  pin.rotation.x=Math.PI;pin.position.y=5.2;grp.add(pin);
       995 +  const beam=new THREE.Mesh(new THREE.CylinderGeometry(.03,.03,5,4),
       996 +    new THREE.MeshBasicMaterial({color:0xffffff,transparent:true,opacity:.35}));
       997 +  beam.position.y=2.6;grp.add(beam);
       998 +  const txt=`★ ${G.name}｜${G.debut}`;
       999 +  const c=makeTextCanvas(txt,{size:13,bold:1,color:G.side==='ally'?'#bfe0ff':'#ffe9a8',
      1000 +    bg:'rgba(6,10,18,.85)'});
      1001 +  const tex=new THREE.CanvasTexture(c);tex.minFilter=THREE.LinearFilter;
      1002 +  const sp=new THREE.Sprite(new THREE.SpriteMaterial({map:tex,transparent:true,depthTest:false}));
      1003 +  const k=1;sp.scale.set(c.width/c.height*k,k,1);sp.position.y=6;grp.add(sp);
      1004 +  grp.position.set(at[0],groundY(at[0],at[1]),at[1]);
      1005 +  scene.add(grp);
      1006 +  m=genMarkers[id]={grp,sp,pin};
      1007 +  if(kia)genKia(m,G);
      1008 +}
      1009 +function genKia(m,G){
      1010 +  const c=makeTextCanvas(`✝ ${G.name}（陣亡）`,{size:13,bold:1,color:'#ff9d8f',bg:'rgba(40,8,5,.9)'});
      1011 +  m.sp.material.map=new THREE.CanvasTexture(c);
      1012 +  m.sp.material.map.minFilter=THREE.LinearFilter;
      1013 +  m.sp.scale.set(c.width/c.height,1,1);
      1014 +  m.pin.material.color.setHex(0x882222);
      1015 +}
      1016 +/*__C6__*/
      1017  </script>
      1018  </body>
      1019  </html>

● Update(index.html)
  ⎿  Added 332 lines, removed 1 line
      1013    m.sp.scale.set(c.width/c.height,1,1);
      1014    m.pin.material.color.setHex(0x882222);
      1015  }
      1016 -/*__C6__*/
      1016 +/* ================= 特效引擎 ================= */
      1017 +const FX=[];
      1018 +function fxAdd(o){FX.push(o);return o;}
      1019 +function fxClear(){for(const f of FX)f.dispose&&f.dispose();FX.length=0;}
      1020 +function glowTex(inner='255,230,160',outer='255,90,20'){
      1021 +  const c=document.createElement('canvas');c.width=c.height=64;
      1022 +  const g=c.getContext('2d');
      1023 +  const gr=g.createRadialGradient(32,32,2,32,32,32);
      1024 +  gr.addColorStop(0,`rgba(${inner},1)`);gr.addColorStop(.35,`rgba(${outer},.85)`);
      1025 +  gr.addColorStop(1,'rgba(0,0,0,0)');
      1026 +  g.fillStyle=gr;g.fillRect(0,0,64,64);
      1027 +  const t=new THREE.CanvasTexture(c);t.minFilter=THREE.LinearFilter;return t;
      1028 +}
      1029 +const TEX_FIRE=glowTex(),TEX_BLUE=glowTex('200,230,255','80,140,255'),
      1030 +      TEX_RED=glowTex('255,160,140','200,40,30'),TEX_SMOKE=glowTex('120,115,108','60,58,55');
      1031 +function sprite(tex,s,x,y,z,op=1){
      1032 +  const sp=new THREE.Sprite(new THREE.SpriteMaterial({map:tex,transparent:true,
      1033 +    opacity:op,blending:THREE.AdditiveBlending,depthWrite:false}));
      1034 +  sp.scale.set(s,s,1);sp.position.set(x,y,z);scene.add(sp);return sp;
      1035 +}
      1036 +/* 爆炸 */
      1037 +function fxExplosion(x,z,big){
      1038 +  const y=groundY(x,z)+.4;
      1039 +  const core=sprite(TEX_FIRE,.5,x,y,z);
      1040 +  const smoke=sprite(TEX_SMOKE,.3,x,y+.5,z,.8);
      1041 +  smoke.material.blending=THREE.NormalBlending;
      1042 +  const sparks=[];
      1043 +  for(let i=0;i<(big?10:5);i++){
      1044 +    const sp=sprite(TEX_FIRE,.3,x,y,z);
      1045 +    sparks.push({sp,vx:(Math.random()-.5)*8,vy:3+Math.random()*6,vz:(Math.random()-.5)*8});
      1046 +  }
      1047 +  let age=0;
      1048 +  fxAdd({step(dt){age+=dt;
      1049 +      const k=age/(big?1.4:.9);
      1050 +      core.scale.setScalar(.5+k*(big?7:3.5));core.material.opacity=Math.max(0,1-k*1.2);
      1051 +      smoke.scale.setScalar(.3+k*(big?9:4));smoke.position.y+=dt*1.4;
      1052 +      smoke.material.opacity=Math.max(0,.75-k*.7);
      1053 +      for(const s of sparks){s.sp.position.x+=s.vx*dt;s.sp.position.z+=s.vz*dt;
      1054 +        s.sp.position.y+=s.vy*dt;s.vy-=14*dt;s.sp.material.opacity=Math.max(0,1-k*1.3);}
      1055 +      return k<1.3;},
      1056 +    dispose(){scene.remove(core,smoke);sparks.forEach(s=>scene.remove(s.sp));}});
      1057 +}
      1058 +/* 砲彈（拋物線曳光） */
      1059 +function fxShell(a,b,opt={}){
      1060 +  const y0=groundY(a[0],a[1])+ (opt.h0||1),y1=groundY(b[0],b[1])+.3;
      1061 +  const apex=(opt.apex||7)+Math.random()*3;
      1062 +  const tr=sprite(opt.naval?TEX_BLUE:TEX_FIRE,.55,a[0],y0,a[1]);
      1063 +  const trail=[];
      1064 +  const dur=opt.dur||(1.1+Math.random()*.5);
      1065 +  let age=0;
      1066 +  // 砲口焰
      1067 +  const mz=sprite(TEX_FIRE,2,a[0],y0,a[1]);
      1068 +  fxAdd({step(dt){age+=dt;
      1069 +      mz.material.opacity=Math.max(0,1-age*6);mz.scale.setScalar(2-age*4);
      1070 +      const k=Math.min(1,age/dur);
      1071 +      const x=a[0]+(b[0]-a[0])*k,z=a[1]+(b[1]-a[1])*k;
      1072 +      const y=y0+(y1-y0)*k+Math.sin(k*Math.PI)*apex;
      1073 +      tr.position.set(x,y,z);
      1074 +      if(trail.length<14&&Math.random()<.6){
      1075 +        const t=sprite(TEX_SMOKE,.35,x,y,z,.5);t.material.blending=THREE.NormalBlending;
      1076 +        trail.push({t,a:0});}
      1077 +      for(const q of trail){q.a+=dt;q.t.material.opacity=Math.max(0,.5-q.a*.8);}
      1078 +      if(k>=1){fxExplosion(b[0]+(Math.random()-.5)*1.2,b[1]+(Math.random()-.5)*1.2,opt.big);return false;}
      1079 +      return true;},
      1080 +    dispose(){scene.remove(tr,mz);trail.forEach(q=>scene.remove(q.t));}});
      1081 +}
      1082 +/* 持續砲擊 */
      1083 +function fxArty(from,to,dur,shells,opt={}){
      1084 +  let age=0,fired=0,total=shells||8;
      1085 +  fxAdd({step(dt){age+=dt;
      1086 +    if(fired<total&&age>fired*(dur/total)){
      1087 +      fired++;
      1088 +      fxShell([from[0]+(Math.random()-.5)*2,from[1]+(Math.random()-.5)*2],
      1089 +              [to[0]+(Math.random()-.5)*2.4,to[1]+(Math.random()-.5)*2.4],opt);
      1090 +    }
      1091 +    return age<dur;}});
      1092 +}
      1093 +/* 機槍曳光 */
      1094 +function fxMG(from,to,dur){
      1095 +  const y0=groundY(from[0],from[1])+.7,y1=groundY(to[0],to[1])+.6;
      1096 +  const geo=new THREE.BufferGeometry();
      1097 +  const N=6,posArr=new Float32Array(N*6);
      1098 +  geo.setAttribute('position',new THREE.BufferAttribute(posArr,3));
      1099 +  const line=new THREE.LineSegments(geo,
      1100 +    new THREE.LineBasicMaterial({color:0xffd86a,transparent:true,opacity:.9,
      1101 +      blending:THREE.AdditiveBlending}));
      1102 +  scene.add(line);
      1103 +  const mz=sprite(TEX_FIRE,1.1,from[0],y0,from[1]);
      1104 +  let age=0;
      1105 +  fxAdd({step(dt){age+=dt;
      1106 +      mz.material.opacity=.4+Math.random()*.6;mz.scale.setScalar(.7+Math.random()*.8);
      1107 +      for(let i=0;i<N;i++){
      1108 +        const k0=Math.random()*.85,k1=k0+.12;
      1109 +        const jx=(Math.random()-.5)*.5,jz=(Math.random()-.5)*.5;
      1110 +        posArr[i*6]=from[0]+(to[0]-from[0])*k0+jx;
      1111 +        posArr[i*6+1]=y0+(y1-y0)*k0;
      1112 +        posArr[i*6+2]=from[1]+(to[1]-from[1])*k0+jz;
      1113 +        posArr[i*6+3]=from[0]+(to[0]-from[0])*k1+jx;
      1114 +        posArr[i*6+4]=y0+(y1-y0)*k1;
      1115 +        posArr[i*6+5]=from[1]+(to[1]-from[1])*k1+jz;
      1116 +      }
      1117 +      geo.attributes.position.needsUpdate=true;
      1118 +      line.material.opacity=Math.random()<.85?.95:.2;
      1119 +      return age<dur;},
      1120 +    dispose(){scene.remove(line,mz);}});
      1121 +}
      1122 +/* 艦隊齊射（艦砲支援） */
      1123 +function fxNaval(dur){
      1124 +  let age=0,next=0;
      1125 +  fxAdd({step(dt){age+=dt;
      1126 +    if(age>next){next=age+.5+Math.random()*.7;
      1127 +      const s=ships[Math.floor(Math.random()*ships.length)];
      1128 +      const f=FORTS[Math.floor(Math.random()*FORTS.length)];
      1129 +      fxShell([s.grp.position.x,s.grp.position.z],[f[0],f[1]],
      1130 +        {naval:1,apex:9,h0:1.2,dur:1.6,big:Math.random()<.4});
      1131 +    }
      1132 +    return age<dur;}});
      1133 +}
      1134 +/* 砲台還擊 */
      1135 +function fxFortFire(dur,at){
      1136 +  let age=0,next=0;
      1137 +  fxAdd({step(dt){age+=dt;
      1138 +    if(age>next){next=age+.8+Math.random()*.9;
      1139 +      const f=at?[at]:FORTS;
      1140 +      const src=f[Math.floor(Math.random()*f.length)];
      1141 +      const s=gunboats[Math.floor(Math.random()*gunboats.length)];
      1142 +      const tgt=at?[src[0]+(Math.random()-.5)*6,src[1]+3+Math.random()*3]
      1143 +                  :[s.grp.position.x,s.grp.position.z];
      1144 +      fxShell([src[0],src[1]],tgt,{apex:7,h0:1.4,dur:1.4});
      1145 +    }
      1146 +    return age<dur;}});
      1147 +}
      1148 +/* 義和團衝鋒（紅色人潮） */
      1149 +function fxBoxerCharge(from,to,n,dur){
      1150 +  const men=[];
      1151 +  for(let i=0;i<n;i++){
      1152 +    const sp=sprite(TEX_RED,.65,from[0],0,from[1],.9);
      1153 +    men.push({sp,off:[(Math.random()-.5)*2.5,(Math.random()-.5)*2.5],
      1154 +      delay:Math.random()*dur*.4,spd:.7+Math.random()*.5});
      1155 +  }
      1156 +  let age=0;
      1157 +  fxAdd({step(dt){age+=dt;
      1158 +      for(const m of men){
      1159 +        const k=Math.max(0,Math.min(1,(age-m.delay)/(dur*.6)*m.spd));
      1160 +        const x=from[0]+(to[0]-from[0])*k+m.off[0],
      1161 +              z=from[1]+(to[1]-from[1])*k+m.off[1];
      1162 +        m.sp.position.set(x,groundY(x,z)+.3+Math.abs(Math.sin(age*9+m.delay*7))*.18,z);
      1163 +        m.sp.material.opacity=k>=1?Math.max(0,.9-(age-m.delay-dur*.6/m.spd)*1.5):.9;
      1164 +      }
      1165 +      return age<dur+1.5;},
      1166 +    dispose(){men.forEach(m=>scene.remove(m.sp));}});
      1167 +}
      1168 +/* 「刀槍不入」請神儀式（紅光法陣） */
      1169 +function fxRitual(at){
      1170 +  const y=groundY(at[0],at[1]);
      1171 +  const ring=new THREE.Mesh(new THREE.RingGeometry(1,2.6,40),
      1172 +    new THREE.MeshBasicMaterial({color:0xff3a22,transparent:true,opacity:.5,
      1173 +      side:THREE.DoubleSide,blending:THREE.AdditiveBlending}));
      1174 +  ring.rotation.x=-Math.PI/2;ring.position.set(at[0],y+.15,at[1]);scene.add(ring);
      1175 +  const parts=[];
      1176 +  for(let i=0;i<26;i++){
      1177 +    const sp=sprite(TEX_RED,.4,at[0]+(Math.random()-.5)*4,y,at[1]+(Math.random()-.5)*4,.8);
      1178 +    parts.push({sp,v:.8+Math.random()*1.6,p:Math.random()*9});
      1179 +  }
      1180 +  let age=0;
      1181 +  fxAdd({step(dt){age+=dt;
      1182 +      ring.scale.setScalar(1+Math.sin(age*3)*.18);
      1183 +      ring.material.opacity=.35+Math.sin(age*6)*.2;
      1184 +      for(const p of parts){
      1185 +        p.sp.position.y+=p.v*dt;
      1186 +        p.sp.material.opacity=.4+Math.sin(age*5+p.p)*.35;
      1187 +        if(p.sp.position.y>y+4)p.sp.position.y=y;
      1188 +      }
      1189 +      return age<12;},
      1190 +    dispose(){scene.remove(ring);parts.forEach(p=>scene.remove(p.sp));}});
      1191 +}
      1192 +/* 火焚（車站／教堂火攻） */
      1193 +function fxBurn(at,dur){
      1194 +  const y=groundY(at[0],at[1]);
      1195 +  const fl=[];
      1196 +  for(let i=0;i<8;i++)fl.push({sp:sprite(TEX_FIRE,.9,at[0]+(Math.random()-.5)*2.4,y+.4,
      1197 +    at[1]+(Math.random()-.5)*2.4),p:Math.random()*9});
      1198 +  let age=0;
      1199 +  fxAdd({step(dt){age+=dt;
      1200 +      for(const f of fl){
      1201 +        f.sp.scale.setScalar(.7+Math.sin(age*9+f.p)*.35);
      1202 +        f.sp.position.y=y+.4+Math.sin(age*4+f.p)*.25;
      1203 +        f.sp.material.opacity=age>dur-1?Math.max(0,dur-age):.95;
      1204 +      }
      1205 +      return age<dur;},
      1206 +    dispose(){fl.forEach(f=>scene.remove(f.sp));}});
      1207 +}
      1208 +/* 裝甲列車推進 */
      1209 +function fxTrain(a,b,dur){
      1210 +  const grp=new THREE.Group();
      1211 +  for(let i=0;i<4;i++){
      1212 +    const car=new THREE.Mesh(new THREE.BoxGeometry(1.1,.55,.55),
      1213 +      new THREE.MeshLambertMaterial({color:i===0?0x2c3340:0x475060}));
      1214 +    car.position.x=-i*1.25;car.position.y=.45;car.castShadow=true;grp.add(car);
      1215 +    if(i===0){const chim=new THREE.Mesh(new THREE.CylinderGeometry(.09,.12,.5,6),matWallDark);
      1216 +      chim.position.set(.3,.95,0);grp.add(chim);}
      1217 +  }
      1218 +  scene.add(grp);
      1219 +  // 找出鐵路曲線上 a,b 最近參數
      1220 +  const uOf=p=>{let best=0,bd=1e9;for(let i=0;i<=100;i++){
      1221 +    const q=railCurve.getPoint(i/100);const d=(q.x-p[0])**2+(q.z-p[1])**2;
      1222 +    if(d<bd){bd=d;best=i/100;}}return best;};
      1223 +  const u0=uOf(a),u1=uOf(b);
      1224 +  let age=0,puff=0;
      1225 +  fxAdd({step(dt){age+=dt;
      1226 +      const k=Math.min(1,age/dur);
      1227 +      const u=u0+(u1-u0)*k;
      1228 +      const p=railCurve.getPoint(u),tg=railCurve.getTangent(u);
      1229 +      grp.position.set(p.x,groundY(p.x,p.z)+.1,p.z);
      1230 +      grp.rotation.y=Math.atan2(tg.x,tg.z)-Math.PI/2;
      1231 +      if(age>puff){puff=age+.3;
      1232 +        const s=sprite(TEX_SMOKE,.6,p.x,groundY(p.x,p.z)+1.3,p.z,.6);
      1233 +        s.material.blending=THREE.NormalBlending;
      1234 +        let a2=0;fxAdd({step(d2){a2+=d2;s.position.y+=d2;s.scale.setScalar(.6+a2);
      1235 +          s.material.opacity=Math.max(0,.6-a2*.5);return a2<1.4;},
      1236 +          dispose(){scene.remove(s);}});}
      1237 +      return age<dur+2;},
      1238 +    dispose(){scene.remove(grp);}});
      1239 +}
      1240 +/* 河運船隊（運補／撤退） */
      1241 +function fxBoats(path,rev,dur){
      1242 +  const curve=RIVCURVES[path];if(!curve)return;
      1243 +  const boats=[];
      1244 +  for(let i=0;i<4;i++){
      1245 +    const g=new THREE.Group();
      1246 +    const hull=new THREE.Mesh(new THREE.BoxGeometry(.9,.22,.34),
      1247 +      new THREE.MeshLambertMaterial({color:0x6b5a40}));
      1248 +    hull.position.y=.18;g.add(hull);
      1249 +    const sail=new THREE.Mesh(new THREE.PlaneGeometry(.5,.6),
      1250 +      new THREE.MeshLambertMaterial({color:0xcabb98,side:THREE.DoubleSide}));
      1251 +    sail.position.y=.6;g.add(sail);
      1252 +    scene.add(g);boats.push({g,off:i*.07});
      1253 +  }
      1254 +  let age=0;
      1255 +  fxAdd({step(dt){age+=dt;
      1256 +      const k=Math.min(1,age/dur);
      1257 +      for(const b of boats){
      1258 +        let u=Math.max(0,Math.min(1,k*.85+b.off));
      1259 +        if(rev)u=1-u;
      1260 +        const p=curve.getPoint(u),tg=curve.getTangent(u);
      1261 +        b.g.position.set(p.x,.18,p.z);
      1262 +        b.g.rotation.y=Math.atan2(tg.x,tg.z)-Math.PI/2*(rev?-1:1);
      1263 +      }
      1264 +      return age<dur+1;},
      1265 +    dispose(){boats.forEach(b=>scene.remove(b.g));}});
      1266 +}
      1267 +/* 圍城紅圈 */
      1268 +function fxSiegeRing(at){
      1269 +  const y=groundY(at[0],at[1]);
      1270 +  const ring=new THREE.Mesh(new THREE.RingGeometry(2.2,2.55,48),
      1271 +    new THREE.MeshBasicMaterial({color:0xc43a2e,transparent:true,opacity:.5,
      1272 +      side:THREE.DoubleSide}));
      1273 +  ring.rotation.x=-Math.PI/2;ring.position.set(at[0],y+.12,at[1]);scene.add(ring);
      1274 +  let age=0;
      1275 +  fxAdd({step(dt){age+=dt;
      1276 +      ring.material.opacity=.3+Math.sin(age*2.4)*.2;
      1277 +      ring.scale.setScalar(1+Math.sin(age*1.2)*.06);
      1278 +      return age<95;},
      1279 +    dispose(){scene.remove(ring);}});
      1280 +}
      1281 +/* 攻佔換旗（持久狀態，可重播） */
      1282 +const CAPTURE_SITES={
      1283 +  dagu:{flags:['gb','jp','ru','de'],pts:FORTS.map(f=>[f[0]-.6,f[1]-.6])},
      1284 +  tianjin:{flags:['jp','gb','us','fr'],pts:[[15,25],[17,25.2],[15.5,27],[17,27]]},
      1285 +  tongzhou:{flags:['jp','ru'],pts:[[-36.8,-44.8],[-35.2,-43.4]]},
      1286 +  legation:{flags:['gb','us','jp','fr'],pts:[[-57.8,-53.4],[-56.4,-53.4],[-57.2,-52.8],[-56.6,-52.9]]},
      1287 +  church:{flags:['fr','jp'],pts:[[-59.8,-50.9],[-59,-50.3]]},
      1288 +};
      1289 +const captureFlags={},capturedSet=new Set();
      1290 +function doCapture(site){
      1291 +  if(capturedSet.has(site))return;capturedSet.add(site);
      1292 +  const s=CAPTURE_SITES[site];if(!s)return;
      1293 +  if(site==='dagu')fortMeshes.forEach(f=>f.flag.visible=false);
      1294 +  captureFlags[site]=s.pts.map((p,i)=>{
      1295 +    const fl=makeFlag(s.flags[i%s.flags.length],2.6,1.2);
      1296 +    fl.position.set(p[0],groundY(p[0],p[1]),p[1]);scene.add(fl);return fl;});
      1297 +}
      1298 +function resetCaptures(){
      1299 +  for(const k of Object.keys(captureFlags)){
      1300 +    captureFlags[k].forEach(f=>scene.remove(f));delete captureFlags[k];}
      1301 +  capturedSet.clear();
      1302 +  fortMeshes.forEach(f=>f.flag.visible=true);
      1303 +}
      1304 +function resetGenerals(){
      1305 +  for(const k of Object.keys(genMarkers)){scene.remove(genMarkers[k].grp);delete genMarkers[k];}
      1306 +}
      1307 +/* 螢幕閃光・通報 */
      1308 +const flashEl=document.getElementById('flashfx');
      1309 +function fxFlash(){flashEl.style.transition='none';flashEl.style.opacity=.55;
      1310 +  requestAnimationFrame(()=>{flashEl.style.transition='opacity .8s';flashEl.style.opacity=0;});}
      1311 +function fxToast(msg){
      1312 +  const log=document.getElementById('evlog');log.style.display='block';
      1313 +  const d=document.createElement('div');d.className='toast';d.textContent='◆ '+msg;
      1314 +  log.appendChild(d);
      1315 +  setTimeout(()=>d.remove(),9000);
      1316 +}
      1317 +/* FX 描述符派發 */
      1318 +function fxDispatch(d){
      1319 +  switch(d.type){
      1320 +    case 'arty':fxArty(d.from,d.to,d.dur||10,d.shells||8,{big:d.big});break;
      1321 +    case 'mg':fxMG(d.from,d.to,d.dur||10);break;
      1322 +    case 'naval':fxNaval(d.dur||20);break;
      1323 +    case 'fortfire':fxFortFire(d.dur||20,d.at);break;
      1324 +    case 'boom':{let i=0;const h=setInterval(()=>{fxExplosion(
      1325 +        d.at[0]+(Math.random()-.5)*2,d.at[1]+(Math.random()-.5)*2,d.big);
      1326 +        if(++i>=d.n)clearInterval(h);},420);break;}
      1327 +    case 'boxerCharge':fxBoxerCharge(d.from,d.to,d.n||14,d.dur||12);break;
      1328 +    case 'ritual':fxRitual(d.at);break;
      1329 +    case 'burn':fxBurn(d.at,d.dur||14);break;
      1330 +    case 'train':fxTrain(d.a,d.b,d.dur||16);break;
      1331 +    case 'boats':fxBoats(d.path,d.rev,d.dur||20);break;
      1332 +    case 'siegeRing':fxSiegeRing(d.at);break;
      1333 +    case 'capture':doCapture(d.site);break;
      1334 +    case 'gen':spawnGeneral(d.id,d.at);break;
      1335 +    case 'kia':spawnGeneral(d.id,d.at,true);break;
      1336 +    case 'flash':fxFlash();break;
      1337 +    case 'toast':fxToast(d.msg);break;
      1338 +    case 'heatwave':document.getElementById('heatwave').style.opacity=.85;break;
      1339 +    case 'rain':setWeather('rain');break;
      1340 +  }
      1341 +}
      1342 +function fxStep(dt){
      1343 +  for(let i=FX.length-1;i>=0;i--){
      1344 +    if(!FX[i].step(dt)){FX[i].dispose&&FX[i].dispose();FX.splice(i,1);}
      1345 +  }
      1346 +}
      1347 +/*__C7__*/
      1348  </script>
      1349  </body>
      1350  </html>

● Update(index.html)
  ⎿  Added 218 lines, removed 1 line
      1344      if(!FX[i].step(dt)){FX[i].dispose&&FX[i].dispose();FX.splice(i,1);}
      1345    }
      1346  }
      1347 -/*__C7__*/
      1347 +/* ================= 天氣系統 ================= */
      1348 +const heatEl=document.getElementById('heatwave'),rainCv=document.getElementById('rainlayer');
      1349 +const rainCtx=rainCv.getContext('2d');
      1350 +let rainOn=false,rainDrops=[];
      1351 +function resizeRain(){rainCv.width=innerWidth;rainCv.height=innerHeight;}
      1352 +resizeRain();addEventListener('resize',resizeRain);
      1353 +for(let i=0;i<160;i++)rainDrops.push({x:Math.random(),y:Math.random(),v:.6+Math.random()*.8,l:.02+Math.random()*.03});
      1354 +function rainStep(dt){
      1355 +  if(!rainOn&&rainCv.style.opacity==='0')return;
      1356 +  rainCtx.clearRect(0,0,rainCv.width,rainCv.height);
      1357 +  if(!rainOn)return;
      1358 +  rainCtx.strokeStyle='rgba(180,200,230,.45)';rainCtx.lineWidth=1.2;
      1359 +  rainCtx.beginPath();
      1360 +  for(const d of rainDrops){
      1361 +    d.y+=d.v*dt;if(d.y>1){d.y=-.05;d.x=Math.random();}
      1362 +    const x=d.x*rainCv.width,y=d.y*rainCv.height;
      1363 +    rainCtx.moveTo(x,y);rainCtx.lineTo(x-6,y+d.l*rainCv.height);
      1364 +  }
      1365 +  rainCtx.stroke();
      1366 +}
      1367 +const WX_TEXT={heat:'盛夏酷暑 36–40°C・行軍多中暑',rain:'驟雨・道路泥濘',night:'夜間作戰'};
      1368 +let curWx='heat';
      1369 +function setWeather(wx){
      1370 +  curWx=wx;
      1371 +  document.getElementById('wxtext').textContent=WX_TEXT[wx]||WX_TEXT.heat;
      1372 +  heatEl.style.opacity=wx==='heat'?.5:0;
      1373 +  rainOn=wx==='rain';rainCv.style.opacity=rainOn?1:0;
      1374 +  setNight(wx==='night');
      1375 +}
      1376 +
      1377 +/* ================= 軍勢移動內插 ================= */
      1378 +function unitStep(T,dt){
      1379 +  for(const o of unitObjs){
      1380 +    const kf=o.u.kf;
      1381 +    let x,z,hp,vis;
      1382 +    if(T<=kf[0][0]){[,x,z,hp,vis]=kf[0];if(T<kf[0][0])vis=kf[0][4]&&kf[0][0]===0?kf[0][4]:0;}
      1383 +    else if(T>=kf[kf.length-1][0]){[,x,z,hp,vis]=kf[kf.length-1];}
      1384 +    else{
      1385 +      let i=1;while(kf[i][0]<T)i++;
      1386 +      const a=kf[i-1],b=kf[i],k=(T-a[0])/(b[0]-a[0]);
      1387 +      x=a[1]+(b[1]-a[1])*k;z=a[2]+(b[2]-a[2])*k;
      1388 +      hp=a[3]+(b[3]-a[3])*k;vis=a[4]; // 可見度取前鍵
      1389 +    }
      1390 +    o.g.position.set(x,groundY(x,z),z);
      1391 +    o.visK+=((vis?1:0)-o.visK)*Math.min(1,dt*2.2);
      1392 +    o.g.visible=o.visK>.03;
      1393 +    o.g.scale.setScalar(Math.max(.001,o.visK));
      1394 +    o.ring.material.opacity=.35+Math.sin(perfT*2.5)*.18;
      1395 +    if(Math.abs(hp-o.lastHp)>.012){o.lastHp=hp;drawUnitBar(o,hp);}
      1396 +    // 兵力消耗 → 士兵方塊遞減
      1397 +    const alive=Math.ceil(o.soldiers.length*Math.max(.15,hp));
      1398 +    o.soldiers.forEach((s,i)=>s.visible=i<alive);
      1399 +  }
      1400 +}
      1401 +
      1402 +/* ================= 時間軸引擎 ================= */
      1403 +let T=0,playing=false,speed=1,mode='auto',evIdx=0;
      1404 +const ltEl=document.getElementById('lowerthird');
      1405 +let ltTimer=null;
      1406 +function showCaption(ev){
      1407 +  document.getElementById('lt-tag').textContent=ev.tag;
      1408 +  document.getElementById('lt-title').textContent=ev.title;
      1409 +  document.getElementById('lt-sub').textContent=ev.sub;
      1410 +  ltEl.classList.add('show');
      1411 +  clearTimeout(ltTimer);
      1412 +  ltTimer=setTimeout(()=>ltEl.classList.remove('show'),15000);
      1413 +}
      1414 +function applyEvent(ev,withFx){
      1415 +  document.getElementById('bigdate').textContent=ev.date;
      1416 +  setWeather(ev.wx);
      1417 +  showCaption(ev);
      1418 +  if(mode==='auto'&&ev.cam){
      1419 +    const lookY=groundY(ev.cam.look[0],ev.cam.look[1]);
      1420 +    camTweenTo(new THREE.Vector3(...ev.cam.pos),
      1421 +      new THREE.Vector3(ev.cam.look[0],lookY,ev.cam.look[1]),3.2);
      1422 +  }
      1423 +  if(withFx)ev.fx.forEach(fxDispatch);
      1424 +}
      1425 +const PERSISTENT=new Set(['gen','kia','capture']);
      1426 +function jumpTo(t){
      1427 +  fxClear();resetCaptures();resetGenerals();
      1428 +  document.getElementById('evlog').innerHTML='';
      1429 +  T=Math.max(0,Math.min(TOTAL_T,t));
      1430 +  evIdx=EVENTS.findIndex(e=>e.t>T);if(evIdx<0)evIdx=EVENTS.length;
      1431 +  // 重播持久狀態（將領登場・攻佔換旗）
      1432 +  for(let i=0;i<evIdx;i++)EVENTS[i].fx.forEach(d=>{if(PERSISTENT.has(d.type))fxDispatch(d);});
      1433 +  if(evIdx>0)applyEvent(EVENTS[evIdx-1],false);
      1434 +  // 立即完成單位位置（避免淡入殘影）
      1435 +  unitObjs.forEach(o=>{o.visK=0;o.lastHp=-1;});
      1436 +  unitStep(T,99);
      1437 +  syncPhaseUI();
      1438 +}
      1439 +function timelineStep(dt){
      1440 +  if(!playing)return;
      1441 +  T+=dt*speed;
      1442 +  while(evIdx<EVENTS.length&&EVENTS[evIdx].t<=T){applyEvent(EVENTS[evIdx],true);evIdx++;}
      1443 +  if(T>=TOTAL_T){T=TOTAL_T;playing=false;playBtn.textContent='▶';
      1444 +    fxToast('節目播畢——可拖曳時間軸重看任一戰役');}
      1445 +  syncPhaseUI();
      1446 +}
      1447 +
      1448 +/* ================= UI ================= */
      1449 +const playBtn=document.getElementById('playbtn');
      1450 +playBtn.onclick=()=>{playing=!playing;playBtn.textContent=playing?'⏸':'▶';
      1451 +  if(playing&&T>=TOTAL_T)jumpTo(0);};
      1452 +document.querySelectorAll('.spd').forEach(b=>b.onclick=()=>{
      1453 +  document.querySelectorAll('.spd').forEach(x=>x.classList.remove('on'));
      1454 +  b.classList.add('on');speed=parseFloat(b.dataset.s);});
      1455 +const modeBtn=document.getElementById('modebtn');
      1456 +modeBtn.onclick=()=>{mode=mode==='auto'?'free':'auto';
      1457 +  modeBtn.textContent=mode==='auto'?'📺 導播運鏡':'🎮 自由視角';
      1458 +  modeBtn.classList.toggle('on',mode==='free');
      1459 +  if(mode==='free')camTween=null;};
      1460 +/* 階段按鈕 */
      1461 +const phasesEl=document.getElementById('phases');
      1462 +PHASES.forEach(p=>{
      1463 +  const d=document.createElement('div');d.className='phase';d.dataset.id=p.id;
      1464 +  d.innerHTML=`<div class="pdate">${p.date}</div><div class="pname">${p.name}</div>`;
      1465 +  d.onclick=()=>{jumpTo(p.t0+1);if(!playing){playing=true;playBtn.textContent='⏸';}};
      1466 +  phasesEl.appendChild(d);
      1467 +});
      1468 +function syncPhaseUI(){
      1469 +  document.querySelectorAll('.phase').forEach(el=>{
      1470 +    const p=PHASES[+el.dataset.id];
      1471 +    el.classList.toggle('active',T>=p.t0&&T<p.t1);
      1472 +  });
      1473 +  document.getElementById('scrub-fill').style.width=(T/TOTAL_T*100)+'%';
      1474 +  document.getElementById('scrub-handle').style.left=(T/TOTAL_T*100)+'%';
      1475 +}
      1476 +/* 時間軸刻度與拖曳 */
      1477 +const scrubEl=document.getElementById('scrubber');
      1478 +EVENTS.forEach(e=>{
      1479 +  const t=document.createElement('div');t.className='evtick';
      1480 +  t.style.left=(e.t/TOTAL_T*100)+'%';scrubEl.appendChild(t);
      1481 +});
      1482 +let scrubbing=false;
      1483 +function scrubAt(e){
      1484 +  const r=scrubEl.getBoundingClientRect();
      1485 +  jumpTo((e.clientX-r.left)/r.width*TOTAL_T);
      1486 +}
      1487 +scrubEl.addEventListener('pointerdown',e=>{scrubbing=true;scrubAt(e);});
      1488 +addEventListener('pointermove',e=>{if(scrubbing)scrubAt(e);});
      1489 +addEventListener('pointerup',()=>scrubbing=false);
      1490 +/* 圖例國旗 */
      1491 +const lf=document.getElementById('legendflags');
      1492 +NATIONS.forEach(n=>{
      1493 +  const c=makeFlagCanvas(n.id);c.className='lg-flag';c.title=n.name;lf.appendChild(c);
      1494 +});
      1495 +/* 戰力面板 */
      1496 +const NATION_ACTIVE_T={us:215};
      1497 +const fpl=document.getElementById('fplist');
      1498 +const maxStr=Math.max(...NATIONS.map(n=>n.strength));
      1499 +const fpEls=[];
      1500 +NATIONS.forEach(n=>{
      1501 +  const d=document.createElement('div');d.className='fp-nation';
      1502 +  const fc=makeFlagCanvas(n.id);fc.className='fp-flag';
      1503 +  d.innerHTML=`<div class="fp-head"></div>
      1504 +    <div class="fp-meta">投入：${n.enter}${n.cmd?'<br>指揮：'+n.cmd:''}${n.note?'<br>'+n.note:''}
      1505 +    <br>8月進京縱隊：約 ${n.column.toLocaleString()} 人</div>
      1506 +    <div class="fp-bar"><i style="width:${n.strength/maxStr*100}%"></i></div>`;
      1507 +  const head=d.querySelector('.fp-head');
      1508 +  head.appendChild(fc);
      1509 +  head.insertAdjacentHTML('beforeend',
      1510 +    `<span class="fp-name">${n.name}</span><span class="fp-num">≈${n.strength.toLocaleString()}</span>`);
      1511 +  fpl.appendChild(d);fpEls.push({el:d,id:n.id});
      1512 +});
      1513 +QING_FORCES.forEach(q=>{
      1514 +  const d=document.createElement('div');d.className='fp-nation '+(q.id==='qing'?'fp-qing':'fp-boxer');
      1515 +  d.innerHTML=`<div class="fp-head"><span class="fp-name">${q.name}</span>
      1516 +    <span class="fp-num">≈${q.strength.toLocaleString()}</span></div>
      1517 +    <div class="fp-meta">指揮：${q.cmd}<br>${q.note}</div>
      1518 +    <div class="fp-bar"><i style="width:100%"></i></div>`;
      1519 +  fpl.appendChild(d);
      1520 +});
      1521 +function forcePanelStep(){
      1522 +  for(const f of fpEls)
      1523 +    f.el.classList.toggle('inactive',T<(NATION_ACTIVE_T[f.id]||0));
      1524 +}
      1525 +/* 來源視窗 */
      1526 +document.getElementById('srcbtn').onclick=()=>document.getElementById('srcmodal').classList.add('show');
      1527 +document.getElementById('srcclose').onclick=()=>document.getElementById('srcmodal').classList.remove('show');
      1528 +document.getElementById('srcmodal').addEventListener('click',e=>{
      1529 +  if(e.target.id==='srcmodal')e.target.classList.remove('show');});
      1530 +/* 開場 */
      1531 +document.getElementById('btn-play').onclick=()=>{
      1532 +  document.getElementById('intro').classList.add('gone');
      1533 +  mode='auto';modeBtn.textContent='📺 導播運鏡';modeBtn.classList.remove('on');
      1534 +  jumpTo(0);playing=true;playBtn.textContent='⏸';
      1535 +};
      1536 +document.getElementById('btn-free').onclick=()=>{
      1537 +  document.getElementById('intro').classList.add('gone');
      1538 +  mode='free';modeBtn.textContent='🎮 自由視角';modeBtn.classList.add('on');
      1539 +  jumpTo(0);playing=true;playBtn.textContent='⏸';
      1540 +  camTween=null;
      1541 +  orbit.target.set(0,0,5);orbit.dist=170;orbit.theta=.8;orbit.phi=.9;orbitApply();
      1542 +};
      1543 +
      1544 +/* ================= 主迴圈 ================= */
      1545 +const clock=new THREE.Clock();
      1546 +let perfT=0;
      1547 +orbitApply();
      1548 +setWeather('heat');
      1549 +(function loop(){
      1550 +  requestAnimationFrame(loop);
      1551 +  const dt=Math.min(.05,clock.getDelta());
      1552 +  perfT+=dt;
      1553 +  timelineStep(dt);
      1554 +  unitStep(T,dt);
      1555 +  fxStep(dt);
      1556 +  camTweenStep(dt);
      1557 +  nightStep(dt);
      1558 +  seaStep(perfT);
      1559 +  flagsStep(perfT);
      1560 +  shipsStep(perfT);
      1561 +  rainStep(dt);
      1562 +  forcePanelStep();
      1563 +  renderer.render(scene,camera);
      1564 +})();
      1565  </script>
      1566  </body>
      1567  </html>

● Update(index.html)
  ⎿  Added 2 lines, removed 2 lines
      688      const u=i/n,pt=curve.getPoint(u),tg=curve.getTangent(u);
      689      const nx=-tg.z,nz=tg.x;
      690      const y=groundY(pt.x,pt.z)+.12;
      691 -    arr.setXYZ(i*2,pt.x+nx*w/2,y,pt.z+nz*w/2);
      692 -    arr.setXYZ(i*2+1,pt.x-nx*w/2,y,pt.z-nz*w/2);
      691 +    arr.setXYZ(i,pt.x+nx*w/2,y,pt.z+nz*w/2);
      692 +    arr.setXYZ(i+n+1,pt.x-nx*w/2,y,pt.z-nz*w/2);
      693    }
      694    geo.computeVertexNormals();
      695    const m=new THREE.Mesh(geo,new THREE.MeshPhongMaterial({color:0x2c5f8a,

● Update(index.html)
  ⎿  Added 2 lines, removed 2 lines
      710    for(let i=0;i<=n;i++){
      711      const u=i/n,pt=railCurve.getPoint(u),tg=railCurve.getTangent(u);
      712      const nx=-tg.z,nz=tg.x,y=groundY(pt.x,pt.z)+.16;
      713 -    arr.setXYZ(i*2,pt.x+nx*.45,y,pt.z+nz*.45);
      714 -    arr.setXYZ(i*2+1,pt.x-nx*.45,y,pt.z-nz*.45);
      713 +    arr.setXYZ(i,pt.x+nx*.45,y,pt.z+nz*.45);
      714 +    arr.setXYZ(i+n+1,pt.x-nx*.45,y,pt.z-nz*.45);
      715    }
      716    const cv=document.createElement('canvas');cv.width=64;cv.height=8;
      717    const g=cv.getContext('2d');g.fillStyle='#3a342c';g.fillRect(0,0,64,8);

● PowerShell($html = Get-Content -Raw -Encoding UTF8 index.html; $m = [regex]::Match($html, '(?s)<script>\s*(.*?)\s*</script>'); $m.Groups[1].Value
            | Set-Content -Encoding U…)
  ⎿  SYNTAX_OK
  ⎿  Allowed by auto mode classifier

● Syntax is valid. Now a runtime smoke test in a headless browser to catch errors the parser can't.

● PowerShell(Remove-Item _check.js; npx --yes playwright --version 2>&1 | Select-Object -First 1)
  ⎿  Version 1.60.0
  ⎿  (timeout 2m)
  ⎿  Allowed by auto mode classifier

● Write(_smoke.mjs)
  ⎿  Wrote 46 lines to _smoke.mjs
      1 import { chromium } from 'playwright';
      2 import path from 'path';
      3
      4 const file = 'file:///' + path.resolve('index.html').replace(/\\/g, '/');
      5 const browser = await chromium.launch({ args: ['--use-gl=angle', '--enable-unsafe-swiftshader'] });
      6 const page = await browser.newPage({ viewport: { width: 1400, height: 900 } });
      7 const errors = [];
      8 page.on('pageerror', e => errors.push('PAGEERROR: ' + e.message));
      9 page.on('console', m => { if (m.type() === 'error') errors.push('CONSOLE: ' + m.text()); });
     … +36 lines (ctrl+o to expand)

● PowerShell(npm ls playwright 2>$null; node _smoke.mjs)
  ⎿  Error: Exit code 1
     D:\codejobs\demo-8-nation-alliance-3d-2
     `-- (empty)

     node:internal/modules/esm/resolve:873
       throw new ERR_MODULE_NOT_FOUND(packageName, fileURLToPath(base), null);
             ^

     Error [ERR_MODULE_NOT_FOUND]: Cannot find package 'playwright' imported from D:\codejobs\demo-8-nation-alliance-3d-2\_smoke.mjs
         at packageResolve (node:internal/modules/esm/resolve:873:9)
     … +11 lines (ctrl+o to expand)

● PowerShell(npm install playwright --no-save 2>&1 | Select-Object -Last 1; npx playwright install chromium 2>&1 | Select-Object -Last 1)
  ⎿  added 2 packages in 1s
     Chrome Headless Shell 148.0.7778.96 (playwright chromium-headless-shell v1223) downloaded to C:\Users\JunYuan Yan\AppData\Local\ms-playwri
     ght\chromium_headless_shell-1223
  ⎿  (timeout 5m)
  ⎿  Allowed by auto mode classifier

● PowerShell(node _smoke.mjs)
  ⎿  Error: Exit code 1
     node:internal/modules/run_main:123
         triggerUncaughtException(
         ^

     page.evaluate: TypeError: Cannot set properties of null (setting 'innerHTML')
         at jumpTo (file:///D:/codejobs/demo-8-nation-alliance-3d-2/index.html:1428:45)
         at eval (eval at evaluate (:302:30), <anonymous>:1:9)
         at UtilityScript.evaluate (<anonymous>:304:16)
         at UtilityScript.<anonymous> (<anonymous>:1:44)
     … +3 lines (ctrl+o to expand)

● The #evlog container was styled but never added to the body. Adding it.

● Update(index.html)
  ⎿  Added 1 line
      221  </div>
      222
      223  <div id="camhint">滑鼠拖曳：旋轉視角　·　滾輪：縮放<br>右鍵拖曳：平移　·　雙擊：聚焦該地</div>
      224 +<div id="evlog"></div>
      225
      226  <div id="timeline">
      227    <div id="phases"></div>

● PowerShell(node _smoke.mjs)
  ⎿  STATE: {"T":668,"evIdx":36,"units":19,"fx":0,"date":"1900.09–10（尾聲）","caption":"瓦德西此刻方才到任"}
     NO_ERRORS
  ⎿  (timeout 3m)
  ⎿  Allowed by auto mode classifier

● Runs clean end to end. Now inspecting the screenshots for visual quality.

  Read 2 files (ctrl+o to expand)

● Intro and opening phase look good. Checking the Dagu naval bombardment and Beijing assault shots.

  Read 3 files (ctrl+o to expand)

● Update(index.html)
  ⎿  Added 1 line, removed 1 line
      946    }
      947    // 國旗（每國一面，清楚識別國別）
      948    (u.flags||[]).slice(0,8).forEach((f,i)=>{
      949 -    const fl=makeFlag(f,2.1+(i%2)*.4,1.05);
      949 +    const fl=makeFlag(f,1.5+(i%2)*.3,.78);
      950      const a=i/Math.max(1,(u.flags.length))*6.283;
      951      fl.position.set(Math.cos(a)*scale*.75,0,Math.sin(a)*scale*.75);
      952      g.add(fl);

● Update(index.html)
  ⎿  Added 1 line, removed 1 line
      955    const bc=document.createElement('canvas');bc.width=160;bc.height=64;
      956    const btex=new THREE.CanvasTexture(bc);btex.minFilter=THREE.LinearFilter;
      957    const bar=new THREE.Sprite(new THREE.SpriteMaterial({map:btex,transparent:true,depthTest:false}));
      958 -  bar.scale.set(3.6,1.45,1);bar.position.y=3.4+scale*.5;g.add(bar);
      958 +  bar.scale.set(2.9,1.16,1);bar.position.y=2.6+scale*.5;g.add(bar);
      959    // 名稱標籤
      960    const lc=makeTextCanvas(u.label,{size:12,bold:1,color:'#fff',
      961      bg:u.side==='ally'?'rgba(20,50,110,.72)':u.side==='qing'?'rgba(110,80,5,.72)':'rgba(120,25,15,.72)'});

● Update(index.html)
  ⎿  Added 2 lines, removed 2 lines
      961      bg:u.side==='ally'?'rgba(20,50,110,.72)':u.side==='qing'?'rgba(110,80,5,.72)':'rgba(120,25,15,.72)'});
      962    const ltex=new THREE.CanvasTexture(lc);ltex.minFilter=THREE.LinearFilter;
      963    const lab=new THREE.Sprite(new THREE.SpriteMaterial({map:ltex,transparent:true,depthTest:false}));
      964 -  const lk=.85;lab.scale.set(lc.width/lc.height*lk,lk,1);
      965 -  lab.position.y=4.6+scale*.5;g.add(lab);
      964 +  const lk=.68;lab.scale.set(lc.width/lc.height*lk,lk,1);
      965 +  lab.position.y=3.6+scale*.5;g.add(lab);
      966    scene.add(g);
      967    const o={u,g,bar,bc,btex,lastHp:-1,soldiers,ring,visK:0};
      968    unitObjs.push(o);return o;

● Now the camera pull-backs for the close-in events:

● PowerShell($f = 'index.html'; $c = Get-Content -Raw -Encoding UTF8 $f
            $swaps = @(…)
  ⎿  DONE
  ⎿  Allowed by auto mode classifier

● PowerShell(node _smoke.mjs)
  ⎿  STATE: {"T":668,"evIdx":36,"units":19,"fx":0,"date":"1900.09–10（尾聲）","caption":"瓦德西此刻方才到任"}
     NO_ERRORS
  ⎿  (timeout 3m)
  ⎿  Allowed by auto mode classifier

  Read 2 files (ctrl+o to expand)

● Update(index.html)
  ⎿  File must be read first

● Update(index.html)
  ⎿  File must be read first

● The external rewrite invalidated my file state — re-reading the relevant sections before editing.

  Searched for 1 pattern, read 1 file (ctrl+o to expand)

● Update(index.html)
  ⎿  Added 3 lines, removed 3 lines
      633    // 海岸線：東南方向入海
      634    const coast=(x-58)+(z-50)*.55;
      635    let h=1.6-Math.max(0,coast)*.16;          // 平原向海緩降
      636 -  h+=Math.exp(-((x+85)**2+(z+25)**2)/2600)*9;   // 西山
      637 -  h+=Math.exp(-((x+40)**2+(z+85)**2)/3000)*11;  // 燕山（北）
      638 -  h+=Math.exp(-((x+95)**2+(z+70)**2)/2200)*13;  // 西北高地
      636 +  h+=Math.exp(-((x+100)**2+(z+62)**2)/700)*8;   // 西山（太行山前）
      637 +  h+=Math.exp(-((x+52)**2+(z+98)**2)/900)*11;   // 燕山（北）
      638 +  h+=Math.exp(-((x+108)**2+(z+92)**2)/800)*13;  // 西北高地
      639    h+=Math.sin(x*.21)*Math.cos(z*.19)*.28;       // 微起伏
      640    if(coast>4)h=Math.min(h,-1.2-(coast-4)*.05);  // 海床
      641    return h;

● Update(index.html)
  ⎿  Added 1 line, removed 1 line
      925  const unitObjs=[];
      926  function buildUnit(u){
      927    const g=new THREE.Group();
      928 -  const scale=Math.min(2.2,.8+Math.log10(u.n)/2.4);
      928 +  const scale=Math.min(1.7,.65+Math.log10(u.n)/3.2);
      929    // 底盤光環
      930    const ring=new THREE.Mesh(new THREE.RingGeometry(scale*.85,scale*1.05,28),
      931      new THREE.MeshBasicMaterial({color:SIDE_SOLDIER[u.side],transparent:true,

● PowerShell(node _smoke.mjs)
  ⎿  STATE: {"T":668,"evIdx":36,"units":19,"fx":0,"date":"1900.09–10（尾聲）","caption":"瓦德西此刻方才到任"}
     NO_ERRORS
  ⎿  (timeout 3m)
  ⎿  Allowed by auto mode classifier

  Read 2 files (ctrl+o to expand)

● Update(index.html)
  ⎿  Added 1 line, removed 1 line
      1001      bg:'rgba(6,10,18,.85)'});
      1002    const tex=new THREE.CanvasTexture(c);tex.minFilter=THREE.LinearFilter;
      1003    const sp=new THREE.Sprite(new THREE.SpriteMaterial({map:tex,transparent:true,depthTest:false}));
      1004 -  const k=1;sp.scale.set(c.width/c.height*k,k,1);sp.position.y=6;grp.add(sp);
      1004 +  const k=.72;sp.scale.set(c.width/c.height*k,k,1);sp.position.y=6;grp.add(sp);
      1005    grp.position.set(at[0],groundY(at[0],at[1]),at[1]);
      1006    scene.add(grp);
      1007    m=genMarkers[id]={grp,sp,pin};

● Update(index.html)
  ⎿  Added 1 line, removed 1 line
      961      bg:u.side==='ally'?'rgba(20,50,110,.72)':u.side==='qing'?'rgba(110,80,5,.72)':'rgba(120,25,15,.72)'});
      962    const ltex=new THREE.CanvasTexture(lc);ltex.minFilter=THREE.LinearFilter;
      963    const lab=new THREE.Sprite(new THREE.SpriteMaterial({map:ltex,transparent:true,depthTest:false}));
      964 -  const lk=.68;lab.scale.set(lc.width/lc.height*lk,lk,1);
      964 +  const lk=.55;lab.scale.set(lc.width/lc.height*lk,lk,1);
      965    lab.position.y=3.6+scale*.5;g.add(lab);
      966    scene.add(g);
      967    const o={u,g,bar,bc,btex,lastHp:-1,soldiers,ring,visK:0};

● Update(_smoke.mjs)
  ⎿  Added 10 lines
      31  await page.waitForTimeout(4000);
      32  await page.screenshot({ path: '_shot_beijing.png' });
      33
      34 +// Tianjin battle
      35 +await page.evaluate(() => { jumpTo(296); playing = true; });
      36 +await page.waitForTimeout(4000);
      37 +await page.screenshot({ path: '_shot_tianjin.png' });
      38 +
      39 +// march on Beijing (Yangcun, heat)
      40 +await page.evaluate(() => { jumpTo(469); playing = true; });
      41 +await page.waitForTimeout(4000);
      42 +await page.screenshot({ path: '_shot_march.png' });
      43 +
      44  // epilogue (Waldersee correction)
      45  await page.evaluate(() => { jumpTo(665); playing = true; });
      46  await page.waitForTimeout(3000);

● PowerShell(node _smoke.mjs)
  ⎿  STATE: {"T":668,"evIdx":36,"units":19,"fx":0,"date":"1900.09–10（尾聲）","caption":"瓦德西此刻方才到任"}
     NO_ERRORS
  ⎿  (timeout 3m)
  ⎿  Allowed by auto mode classifier

  Read 3 files (ctrl+o to expand)

● PowerShell(Remove-Item _smoke.mjs, _shot_*.png -Force; Remove-Item node_modules, package-lock.json, package.json -Recurse -Force -ErrorAction
            SilentlyContinue; Get-ChildIt…)
  ⎿  Name
     ----
     .git
     index.html
  ⎿  Allowed by auto mode classifier

● 完成。index.html 單一檔案即為完整作品（約 1,700 行，僅依賴 Three.js CDN），直接用瀏覽器開啟即可。已用無頭瀏覽器跑完全程 680
  秒時間軸驗證：零錯誤，六大戰役的運鏡、字幕、特效、換旗全部如期觸發。

  呈現方式：深色「電視特別節目」風格——開場片頭卡、左下戰況速報字幕條（lower-third）、右上日期與天氣、掃描線與暗角質感。可選「自動播放（導播運鏡）」
  或「自由探索」，隨時可拖曳旋轉／滾輪縮放／右鍵平移／雙擊聚焦，底部時間軸有六大戰役按鈕、拖曳桿、0.5×–4× 變速。

  地圖要素：渤海灣（動態海面）、海河／北運河／通惠河、京津鐵路（枕木貼圖）、大沽四砲台、天津城與紫竹林租界、廊坊車站、楊村、北倉、通州，以及北京內外
  城——朝陽門、廣渠門、東便門、正陽門、崇文門、德勝門、西直門、水門皆有城樓與門名，另有紫禁城、東交民巷使館區、西什庫教堂。

  雙層識別：聯軍單位統一藍色系底盤，但每支部隊插各自國旗（八國旗幟皆為 canvas
  繪製、隨風飄動）；清軍黃（黃龍旗）、義和團紅（「義」字旗）。每支軍勢有兵力／士氣條，數值隨戰損即時遞減。

  時序校正：每位將領標籤附首次登場日期（西摩爾 6/10、董福祥 6/18、羅榮光 6/17、蓋斯利／沙飛 7月底、山口素臣／李涅維奇 8/4…）；聶士成 7/9
  八里台陣亡轉為 ✝ 標記；瓦德西只在「北京陷落後」的尾聲事件登場，並以「史實校正」字幕明確說明他 10/17 才進駐北京。

  兵力面板：右側列八國各自概數、進京縱隊人數（日約一萬最多、義奧僅數十最少）、投入時點與指揮官；美軍在 7
  月參戰前會顯示為灰色未投入狀態。「資料來源備註」按鈕彈窗列出 Fleming、Osprey 戰史、日英官方戰史等出處，並註明皆為估計範圍。

  特效：艦砲齊射與砲台對轟（拋物線曳光彈＋爆炸）、馬克沁機槍曳光、野戰砲集火、義和團紅色人潮衝鋒與「刀槍不入」請神法陣、夜襲（晝夜光照切換）、裝甲列
  車推進、海河帆船運補、酷暑熱浪疊層與 8 月驟雨、攻佔後換插聯軍旗。

✻ Cooked for 41m 3s

※ recap: Built the 1900 Eight-Nation Alliance 3D interactive documentary as a single index.html with timeline, battles, flags, generals, and
  effects. All verified error-free in headless browser tests. Next action: open index.html in your browser to view it. (disable recaps in /config)