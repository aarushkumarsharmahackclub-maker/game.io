# game.io
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.*;
import java.util.List;

/**
 * Isolated Island Survival - Pure Java (Swing/AWT only)
 * Spawn on a procedurally generated island, gather resources, craft a raft, and escape.
 * Better graphics via antialiasing, layered shapes, gradients, and ambient effects.
 */
public class IslandSurvival extends JPanel implements KeyListener, ActionListener {
    private static final int WIDTH = 1100;
    private static final int HEIGHT = 750;
    private static final int WORLD = 180;          // tiles
    private static final double SCALE = 28.0;      // world units to pixels
    private static final double PLAYER_SPEED = 3.2;
    private static final double GATHER_RANGE = 36;

    private final int[][] terrain;                 // 0=deep water, 1=shallow, 2=sand, 3=grass
    private final List<Resource> resources = new ArrayList<>();
    private final Player player;
    private final boolean[] keys = new boolean[512];
    private double camX, camY;
    private int tick = 0;
    private boolean hasRaft = false;
    private boolean won = false;
    private String status = "Welcome! Gather wood, stone & food. Craft raft (C) then escape on beach (E).";

    public IslandSurvival() {
        setPreferredSize(new Dimension(WIDTH, HEIGHT));
        setBackground(new Color(135, 206, 235));
        setFocusable(true);
        addKeyListener(this);

        terrain = new int[WORLD][WORLD];
        generateIsland();
        player = new Player(WORLD * SCALE / 2, WORLD * SCALE / 2);
        centerCamera();

        javax.swing.Timer timer = new javax.swing.Timer(16, this);
        timer.start();
    }

    private void generateIsland() {
        Random rand = new Random(System.currentTimeMillis() % 10000);
        double cx = WORLD / 2.0;
        double cy = WORLD / 2.0;
        double radius = 62;

        for (int y = 0; y < WORLD; y++) {
            for (int x = 0; x < WORLD; x++) {
                double dist = Math.hypot(x - cx, y - cy);
                double noise = (rand.nextDouble() - 0.5) * 8.5;
                dist += noise;

                if (dist > radius + 18) terrain[y][x] = 0;
                else if (dist > radius + 6) terrain[y][x] = 1;
                else if (dist > radius - 8) terrain[y][x] = 2;
                else terrain[y][x] = 3;
            }
        }

        // Trees (wood)
        for (int i = 0; i < 90; i++) {
            int x = rand.nextInt(WORLD);
            int y = rand.nextInt(WORLD);
            if (terrain[y][x] == 3) {
                resources.add(new Resource("tree", (x + 0.5) * SCALE, (y + 0.5) * SCALE, 4 + rand.nextInt(3)));
            }
        }
        // Rocks (stone)
        for (int i = 0; i < 55; i++) {
            int x = rand.nextInt(WORLD);
            int y = rand.nextInt(WORLD);
            if (terrain[y][x] >= 2) {
                resources.add(new Resource("rock", (x + 0.5) * SCALE, (y + 0.5) * SCALE, 2 + rand.nextInt(2)));
            }
        }
        // Bushes (food)
        for (int i = 0; i < 70; i++) {
            int x = rand.nextInt(WORLD);
            int y = rand.nextInt(WORLD);
            if (terrain[y][x] == 3) {
                resources.add(new Resource("bush", (x + 0.5) * SCALE, (y + 0.5) * SCALE, 2 + rand.nextInt(2)));
            }
        }
    }

    private void centerCamera() {
        camX = player.x - WIDTH / 2.0;
        camY = player.y - HEIGHT / 2.0;
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        if (won) return;
        tick++;

        // Movement
        double dx = 0, dy = 0;
        if (keys[KeyEvent.VK_W] || keys[KeyEvent.VK_UP]) dy -= 1;
        if (keys[KeyEvent.VK_S] || keys[KeyEvent.VK_DOWN]) dy += 1;
        if (keys[KeyEvent.VK_A] || keys[KeyEvent.VK_LEFT]) dx -= 1;
        if (keys[KeyEvent.VK_D] || keys[KeyEvent.VK_RIGHT]) dx += 1;

        if (dx != 0 || dy != 0) {
            double len = Math.hypot(dx, dy);
            dx = dx / len * PLAYER_SPEED;
            dy = dy / len * PLAYER_SPEED;

            // Soft collision with deep water
            double nx = player.x + dx;
            double ny = player.y + dy;
            int tx = (int) (nx / SCALE);
            int ty = (int) (ny / SCALE);
            if (tx >= 0 && tx < WORLD && ty >= 0 && ty < WORLD && terrain[ty][tx] != 0) {
                player.x = nx;
                player.y = ny;
            }
        }

        // Smooth camera follow
        double targetCamX = player.x - WIDTH / 2.0;
        double targetCamY = player.y - HEIGHT / 2.0;
        camX += (targetCamX - camX) * 0.12;
        camY += (targetCamY - camY) * 0.12;

        // Day/night cycle (subtle)
        // status update
        if (tick % 30 == 0) {
            status = String.format("Wood: %d  Stone: %d  Food: %d  |  %s",
                    player.wood, player.stone, player.food,
                    hasRaft ? "Raft ready! Go to beach and press E" : "Press C to craft raft (needs 8W+4S+4F)");
        }

        repaint();
    }

    private void tryGather() {
        Resource closest = null;
        double best = GATHER_RANGE;
        for (Resource r : resources) {
            if (r.amount <= 0) continue;
            double d = Math.hypot(player.x - r.x, player.y - r.y);
            if (d < best) {
                best = d;
                closest = r;
            }
        }
        if (closest != null) {
            closest.amount--;
            switch (closest.type) {
                case "tree" -> player.wood++;
                case "rock" -> player.stone++;
                case "bush" -> player.food++;
            }
            if (closest.amount <= 0) resources.remove(closest);
            status = "Gathered " + closest.type + "!";
        } else {
            status = "Nothing nearby to gather.";
        }
    }

    private void tryCraft() {
        if (hasRaft) {
            status = "You already have a raft!";
            return;
        }
        if (player.wood >= 8 && player.stone >= 4 && player.food >= 4) {
            player.wood -= 8;
            player.stone -= 4;
            player.food -= 4;
            hasRaft = true;
            status = "Raft crafted! Head to the sandy beach and press E to escape.";
        } else {
            status = "Need 8 Wood + 4 Stone + 4 Food to craft raft.";
        }
    }

    private void tryEscape() {
        if (!hasRaft) {
            status = "You need a raft first (press C).";
            return;
        }
        int tx = (int) (player.x / SCALE);
        int ty = (int) (player.y / SCALE);
        if (tx >= 0 && ty >= 0 && tx < WORLD && ty < WORLD && terrain[ty][tx] == 2) {
            won = true;
            status = "You escaped the island! Congratulations!";
        } else {
            status = "Go to the sandy beach to launch the raft.";
        }
    }

    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        Graphics2D g2 = (Graphics2D) g;
        g2.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g2.setRenderingHint(RenderingHints.KEY_RENDERING, RenderingHints.VALUE_RENDER_QUALITY);

        // Day/night tint
        float dayFactor = (float) (0.7 + 0.3 * Math.sin(tick * 0.002));
        g2.setComposite(AlphaComposite.getInstance(AlphaComposite.SRC_OVER, 1f));

        // Draw visible terrain
        int startX = Math.max(0, (int) (camX / SCALE) - 1);
        int endX = Math.min(WORLD, (int) ((camX + WIDTH) / SCALE) + 2);
        int startY = Math.max(0, (int) (camY / SCALE) - 1);
        int endY = Math.min(WORLD, (int) ((camY + HEIGHT) / SCALE) + 2);

        for (int y = startY; y < endY; y++) {
            for (int x = startX; x < endX; x++) {
                double px = x * SCALE - camX;
                double py = y * SCALE - camY;
                Color c;
                switch (terrain[y][x]) {
                    case 0 -> c = new Color(20, 80, 160);
                    case 1 -> c = new Color(40, 140, 200);
                    case 2 -> c = new Color(238, 214, 140);
                    default -> c = new Color(50 + (x * y % 30), 140 + (x % 20), 40 + (y % 15));
                }
                // Slight day tint
                c = new Color(
                        Math.min(255, (int) (c.getRed() * dayFactor + 10)),
                        Math.min(255, (int) (c.getGreen() * dayFactor)),
                        Math.min(255, (int) (c.getBlue() * dayFactor + 5))
                );
                g2.setColor(c);
                g2.fillRect((int) px, (int) py, (int) SCALE + 1, (int) SCALE + 1);
            }
        }

        // Water waves (simple animated lines on shallow/deep)
        g2.setStroke(new BasicStroke(1.2f));
        g2.setColor(new Color(180, 220, 255, 80));
        for (int i = 0; i < 8; i++) {
            int wy = (int) (HEIGHT * 0.1 + i * 40 + Math.sin(tick * 0.05 + i) * 6);
            g2.drawLine(0, wy, WIDTH, wy + 4);
        }

        // Resources (detailed drawings)
        for (Resource r : resources) {
            if (r.amount <= 0) continue;
            double sx = r.x - camX;
            double sy = r.y - camY;
            if (sx < -50 || sx > WIDTH + 50 || sy < -50 || sy > HEIGHT + 50) continue;

            switch (r.type) {
                case "tree" -> drawTree(g2, (int) sx, (int) sy);
                case "rock" -> drawRock(g2, (int) sx, (int) sy);
                case "bush" -> drawBush(g2, (int) sx, (int) sy);
            }
        }

        // Player (detailed character)
        drawPlayer(g2, (int) (player.x - camX), (int) (player.y - camY));

        // Soft vignette / night overlay
        if (dayFactor < 0.85) {
            g2.setComposite(AlphaComposite.getInstance(AlphaComposite.SRC_OVER, (float) (0.85 - dayFactor) * 0.6f));
            g2.setColor(new Color(10, 20, 40));
            g2.fillRect(0, 0, WIDTH, HEIGHT);
            g2.setComposite(AlphaComposite.SrcOver);
        }

        // HUD
        drawHUD(g2);
    }

    private void drawTree(Graphics2D g2, int x, int y) {
        // Shadow
        g2.setColor(new Color(0, 0, 0, 40));
        g2.fillOval(x - 14, y + 8, 28, 12);
        // Trunk
        g2.setColor(new Color(101, 67, 33));
        g2.fillRoundRect(x - 4, y - 6, 8, 28, 4, 4);
        // Foliage layers
        g2.setColor(new Color(34, 139, 34));
        g2.fillOval(x - 18, y - 32, 36, 28);
        g2.setColor(new Color(46, 160, 50));
        g2.fillOval(x - 14, y - 38, 28, 24);
        g2.setColor(new Color(60, 180, 60));
        g2.fillOval(x - 8, y - 28, 16, 14);
    }

    private void drawRock(Graphics2D g2, int x, int y) {
        g2.setColor(new Color(0, 0, 0, 30));
        g2.fillOval(x - 12, y + 6, 24, 10);
        g2.setColor(new Color(120, 120, 130));
        int[] xs = {x - 16, x - 6, x + 10, x + 18, x + 4, x - 10};
        int[] ys = {y + 4, y - 12, y - 10, y + 2, y + 14, y + 10};
        g2.fillPolygon(xs, ys, 6);
        g2.setColor(new Color(180, 180, 190));
        g2.fillOval(x - 6, y - 6, 10, 8);
    }

    private void drawBush(Graphics2D g2, int x, int y) {
        g2.setColor(new Color(0, 0, 0, 25));
        g2.fillOval(x - 12, y + 4, 24, 8);
        g2.setColor(new Color(34, 120, 40));
        g2.fillOval(x - 14, y - 10, 28, 22);
        g2.setColor(new Color(50, 160, 60));
        g2.fillOval(x - 8, y - 14, 16, 16);
        // Berries
        g2.setColor(new Color(200, 40, 40));
        g2.fillOval(x - 6, y - 4, 5, 5);
        g2.fillOval(x + 2, y - 2, 4, 4);
        g2.fillOval(x - 2, y + 2, 4, 4);
    }

    private void drawPlayer(Graphics2D g2, int x, int y) {
        // Shadow
        g2.setColor(new Color(0, 0, 0, 50));
        g2.fillOval(x - 12, y + 10, 24, 10);
        // Legs
        g2.setColor(new Color(90, 60, 40));
        g2.fillRoundRect(x - 8, y + 4, 6, 14, 3, 3);
        g2.fillRoundRect(x + 2, y + 4, 6, 14, 3, 3);
        // Body
        g2.setColor(new Color(70, 130, 180));
        g2.fillRoundRect(x - 10, y - 8, 20, 16, 6, 6);
        // Arms
        g2.setColor(new Color(255, 220, 180));
        g2.fillOval(x - 14, y - 4, 6, 10);
        g2.fillOval(x + 8, y - 4, 6, 10);
        // Head
        g2.setColor(new Color(255, 220, 180));
        g2.fillOval(x - 7, y - 20, 14, 14);
        // Hair
        g2.setColor(new Color(60, 40, 20));
        g2.fillArc(x - 7, y - 22, 14, 12, 0, 180);
        // Eyes
        g2.setColor(Color.BLACK);
        g2.fillOval(x - 4, y - 16, 2, 2);
        g2.fillOval(x + 2, y - 16, 2, 2);
    }

    private void drawHUD(Graphics2D g2) {
        // Semi-transparent panel
        g2.setColor(new Color(0, 0, 0, 140));
        g2.fillRoundRect(12, 12, 420, 70, 12, 12);
        g2.setColor(Color.WHITE);
        g2.setFont(new Font("SansSerif", Font.BOLD, 16));
        g2.drawString("Isolated Island Survival", 24, 36);
        g2.setFont(new Font("SansSerif", Font.PLAIN, 14));
        g2.drawString(status, 24, 58);

        // Mini legend
        g2.setFont(new Font("SansSerif", Font.PLAIN, 12));
        g2.drawString("WASD/Arrows: Move   Space: Gather   C: Craft   E: Escape   Esc: Quit", 12, HEIGHT - 16);

        if (won) {
            g2.setColor(new Color(0, 0, 0, 180));
            g2.fillRect(0, 0, WIDTH, HEIGHT);
            g2.setColor(new Color(100, 255, 120));
            g2.setFont(new Font("SansSerif", Font.BOLD, 42));
            String win = "YOU ESCAPED!";
            FontMetrics fm = g2.getFontMetrics();
            g2.drawString(win, (WIDTH - fm.stringWidth(win)) / 2, HEIGHT / 2 - 20);
            g2.setFont(new Font("SansSerif", Font.PLAIN, 20));
            g2.setColor(Color.WHITE);
            String sub = "Thanks for playing. Close the window to exit.";
            g2.drawString(sub, (WIDTH - g2.getFontMetrics().stringWidth(sub)) / 2, HEIGHT / 2 + 30);
        }
    }

    // Input
    @Override public void keyPressed(KeyEvent e) {
        int k = e.getKeyCode();
        if (k < keys.length) keys[k] = true;
        if (k == KeyEvent.VK_SPACE) tryGather();
        if (k == KeyEvent.VK_C) tryCraft();
        if (k == KeyEvent.VK_E) tryEscape();
        if (k == KeyEvent.VK_ESCAPE) System.exit(0);
    }
    @Override public void keyReleased(KeyEvent e) {
        int k = e.getKeyCode();
        if (k < keys.length) keys[k] = false;
    }
    @Override public void keyTyped(KeyEvent e) {}

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("Isolated Island Survival - Pure Java");
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setResizable(false);
            IslandSurvival game = new IslandSurvival();
            frame.add(game);
            frame.pack();
            frame.setLocationRelativeTo(null);
            frame.setVisible(true);
            game.requestFocusInWindow();
        });
    }

    // Inner classes
    static class Player {
        double x, y;
        int wood = 0, stone = 0, food = 0;
        Player(double x, double y) { this.x = x; this.y = y; }
    }

    static class Resource {
        String type;
        double x, y;
        int amount;
        Resource(String type, double x, double y, int amount) {
            this.type = type;
            this.x = x;
            this.y = y;
            this.amount = amount;
        }
    }
}