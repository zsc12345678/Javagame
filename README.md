# Javagame
package MUDgame;

import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

public class Game {
    private Player player;
    private List<Scene> scenes;
    private List<Skill> allSkills;
    private Scanner scanner = new Scanner(System.in);

    // 初始化游戏
    public void initGame() {
        // 1. 创建玩家
        System.out.println("==================================================");
        System.out.println("欢迎来到命令行MUD游戏！");
        System.out.println("==================================================");
        System.out.print("请输入你的角色名称：");
        String playerName = scanner.nextLine();
        player = new Player(playerName);
        System.out.println("👋 欢迎你，" + playerName + "！当前等级：" + player.getLevel() + "，HP：" + player.getHp() + "，攻击力：" + player.getAttack());

        // 2. 创建所有技能
        allSkills = new ArrayList<>();
        allSkills.add(new Skill("基础拳", 12, 1, 90));
        allSkills.add(new Skill("快剑", 22, 2, 75));
        allSkills.add(new Skill("暴击斩", 35, 3, 60));

        // 3. 创建场景
        scenes = new ArrayList<>();
        scenes.add(new SkillPracticeScene(
                "练功房",
                "这里是练习技能的绝佳场所，刻苦练习可获得技能点，解锁更强招式！",
                allSkills
        ));
        scenes.add(new NpcBattleScene(
                "比武场",
                "这里有各路高手等你来挑战，胜利可升级变强，但要注意安全！"
        ));
    }

    // 显示主菜单
    public void showMainMenu() {
        System.out.println("\n==================================================");
        System.out.println("【主菜单】");
        System.out.println("==================================================");
        for (int i = 0; i < scenes.size(); i++) {
            System.out.println((i+1) + ". 进入" + scenes.get(i).getName());
        }
        System.out.println((scenes.size()+1) + ". 退出游戏");
        System.out.print("输入选项编号：");
    }

    // 启动游戏
    public void start() {
        initGame();
        while (true) {
            showMainMenu();
            int choice = scanner.nextInt();
            scanner.nextLine(); // 吸收换行

            if (choice >= 1 && choice <= scenes.size()) {
                // 进入选择的场景
                scenes.get(choice-1).enter(player);
            } else if (choice == scenes.size() + 1) {
                // 退出游戏
                System.out.println("👋 感谢游玩！下次再见～");
                scanner.close();
                System.exit(0);
            } else {
                System.out.println("❌ 无效选项，请重新输入！");
            }
        }
    }

    // 程序入口
    public static void main(String[] args) {
        Game game = new Game();
        game.start();
    }
}
package MUDgame;
import java.util.Random;

public class Skill {
    private String name;
    private int damage;
    private int cost;
    private int successRate; // 百分比（0-100）
    private static final Random random = new Random();

    public Skill(String name, int damage, int cost, int successRate) {
        this.name = name;
        this.damage = damage;
        this.cost = cost;
        this.successRate = successRate;
    }

    // 计算实际伤害（基础伤害±20%波动）
    public int calculateRealDamage(int playerAttack) {
        double fluctuation = 0.8 + random.nextDouble() * 0.4; // 0.8~1.2
        int base = (int) (damage * fluctuation);
        int growthBonus = (int) (playerAttack * 0.3); // 玩家攻击力加成
        return base + growthBonus;
    }

    // 判定技能是否命中
    public boolean isHit() {
        return random.nextInt(100) < successRate;
    }

    // Getter 方法
    public String getName() { return name; }
    public int getCost() { return cost; }
    public int getSuccessRate() { return successRate; }
    public int getDamage() { return damage; } // 新增此行（缺失的方法）
}
package MUDgame;

import java.util.ArrayList;
import java.util.List;

public class Player {
    private String name;
    private int level;
    private int hp;
    private int attack;
    private int skillPoints;
    private List<Skill> masteredSkills;

    public Player(String name) {
        this.name = name;
        this.level = 1;
        this.hp = 100;
        this.attack = 10;
        this.skillPoints = 0;
        this.masteredSkills = new ArrayList<>();
    }

    // 获得技能点
    public void gainSkillPoint() {
        this.skillPoints++;
        System.out.println("✅ 获得1点技能点！当前技能点：" + skillPoints);
    }

    // 学习技能
    public boolean learnSkill(Skill skill) {
        if (skillPoints >= skill.getCost()) {
            masteredSkills.add(skill);
            skillPoints -= skill.getCost();
            System.out.println("🎉 成功学会技能【" + skill.getName() + "】！剩余技能点：" + skillPoints);
            return true;
        } else {
            System.out.println("❌ 技能点不足（需" + skill.getCost() + "点），无法学习！");
            return false;
        }
    }

    // 玩家攻击（选择技能）
    public int attack(Skill skill) {
        if (skill.isHit()) {
            int damage = skill.calculateRealDamage(attack);
            System.out.println("⚔️ " + name + " 使用【" + skill.getName() + "】命中目标！");
            return damage;
        } else {
            System.out.println("⚠️ " + name + " 使用【" + skill.getName() + "】未命中！");
            return 0;
        }
    }

    // 承受伤害
    public void takeDamage(int damage) {
        this.hp = Math.max(0, this.hp - damage);
        System.out.println("💔 " + name + " 受到" + damage + "点伤害！当前HP：" + hp);
    }

    // 战斗胜利升级
    public void levelUp() {
        this.level++;
        this.attack += 2;
        this.hp = 100; // 满血复活
        System.out.println("🏆 升级啦！当前等级：" + level + "，攻击力：" + attack);
    }

    // 判断是否存活
    public boolean isAlive() {
        return hp > 0;
    }

    // Getter 方法
    public String getName() { return name; }
    public int getHp() { return hp; }
    public int getSkillPoints() { return skillPoints; }
    public List<Skill> getMasteredSkills() { return masteredSkills; }
    public void setHp(int hp) { this.hp = hp; } // 失败后恢复H
    public int getLevel() { return level; } // 新增此行
    public int getAttack() { return attack; } // 新增此行（当前缺失）
}
package MUDgame;

import java.util.Random;

public class NPC {
    private String name;
    private int hp;
    private int attack;
    private int difficulty;
    private static final Random random = new Random();

    // 随机生成NPC属性（难度1-2）
    public NPC(int difficulty) {
        this.difficulty = difficulty;
        this.name = difficulty == 1 ? "山贼" : "武林高手";
        this.hp = difficulty == 1 ? random.nextInt(41) + 80 : random.nextInt(51) + 100; // 80-120 / 100-150
        this.attack = difficulty == 1 ? random.nextInt(8) + 8 : random.nextInt(10) + 12; // 8-15 / 12-21
    }

    // NPC攻击（普通攻击，无技能）
    public int attack() {
        int damage = (int) (attack * (0.9 + random.nextDouble() * 0.2)); // 0.9~1.1波动
        System.out.println("👹 " + name + " 发起普通攻击！");
        return damage;
    }

    // 承受伤害
    public void takeDamage(int damage) {
        this.hp = Math.max(0, this.hp - damage);
        System.out.println("🩸 " + name + " 受到" + damage + "点伤害！当前HP：" + hp);
    }

    // 判断是否存活
    public boolean isAlive() {
        return hp > 0;
    }

    // Getter 方法
    public String getName() { return name; }
    public int getHp() { return hp; }
    public int getAttack() { return attack; }
}
package MUDgame;
public abstract class Scene {
    protected String name;
    protected String description;

    public Scene(String name, String description) {
        this.name = name;
        this.description = description;
    }

    // 抽象方法：进入场景（子类实现具体逻辑）
    public abstract void enter(Player player);

    // Getter 方法
    public String getName() { return name; }
}
package MUDgame;

import java.util.List;
import java.util.Scanner;

public class SkillPracticeScene extends Scene {
    private List<Skill> allSkills; // 所有可学习技能
    private Scanner scanner = new Scanner(System.in);

    public SkillPracticeScene(String name, String description, List<Skill> allSkills) {
        super(name, description);
        this.allSkills = allSkills;
    }

    @Override
    public void enter(Player player) {
        System.out.println("\n==================================================");
        System.out.println("【进入" + name + "】");
        System.out.println(description);
        System.out.println("==================================================");

        while (true) {
            System.out.println("\n请选择操作：");
            System.out.println("1. 练习技能（获得技能点）");
            System.out.println("2. 学习新技能");
            System.out.println("3. 返回主菜单");
            System.out.print("输入选项编号：");
            int choice = scanner.nextInt();
            scanner.nextLine(); // 吸收换行

            switch (choice) {
                case 1:
                    practiceSkill(player);
                    break;
                case 2:
                    learnNewSkill(player);
                    break;
                case 3:
                    System.out.println("📤 退出练习场景，返回主菜单...");
                    return;
                default:
                    System.out.println("❌ 无效选项，请重新输入！");
            }
        }
    }package MUDgame;

import java.util.Random;
import java.util.Scanner;

public class NpcBattleScene extends Scene {
    private Scanner scanner = new Scanner(System.in);
    private static final Random random = new Random();

    public NpcBattleScene(String name, String description) {
        super(name, description);
    }

    @Override
    public void enter(Player player) {
        System.out.println("\n==================================================");
        System.out.println("【进入" + name + "】");
        System.out.println(description);
        System.out.println("==================================================");

        // 随机生成1-2难度的NPC
        int difficulty = random.nextInt(2) + 1;
        NPC npc = new NPC(difficulty);
        System.out.println("⚠️  遭遇" + npc.getName() + "！");
        System.out.println("NPC信息：HP=" + npc.getHp() + "，攻击力=" + npc.getAttack());

        // 检查玩家是否有技能
        if (player.getMasteredSkills().isEmpty()) {
            System.out.println("❌ 你还没学会任何技能，无法战斗！请先去练习场景学习技能～");
            return;
        }

        System.out.print("是否开始战斗？（1=是，0=否）：");
        int startChoice = scanner.nextInt();
        if (startChoice != 1) {
            System.out.println("📤 退出战斗场景，返回主菜单...");
            return;
        }

        // 战斗流程（回合制）
        battleLoop(player, npc);
    }

    // 战斗循环
    private void battleLoop(Player player, NPC npc) {
        while (player.isAlive() && npc.isAlive()) {
            // 玩家回合
            System.out.println("\n--------------------------------------------------");
            System.out.println("你的回合（当前HP：" + player.getHp() + "）");
            System.out.println("请选择技能：");
            for (int i = 0; i < player.getMasteredSkills().size(); i++) {
                Skill skill = player.getMasteredSkills().get(i);
                System.out.println((i+1) + ". " + skill.getName() + "（成功率：" + skill.getSuccessRate() + "%）");
            }
            System.out.print("输入技能编号：");
            int skillChoice = scanner.nextInt() - 1;
            Skill selectedSkill = player.getMasteredSkills().get(skillChoice);

            // 玩家攻击
            int playerDamage = player.attack(selectedSkill);
            npc.takeDamage(playerDamage);
            if (!npc.isAlive()) {
                System.out.println("🎉 战斗胜利！" + npc.getName() + "已被击败！");
                player.levelUp();
                break;
            }

            // NPC回合
            System.out.println("\n--------------------------------------------------");
            System.out.println(npc.getName() + "的回合（当前HP：" + npc.getHp() + "）");
            int npcDamage = npc.attack();
            player.takeDamage(npcDamage);
            if (!player.isAlive()) {
                System.out.println("💀 战斗失败！你被" + npc.getName() + "击败了...");
                player.setHp(50); // 失败后恢复至50HP
                break;
            }
        }

        // 战斗结束，返回主菜单
        System.out.println("\n--------------------------------------------------");
        System.out.print("按回车键返回主菜单...");
        scanner.nextLine();
        scanner.nextLine(); // 等待用户确认
    }
}
