# Creating-a-User-Interface-1

import java.awt.*;
import java.awt.event.ActionEvent;
import java.io.BufferedWriter;
import java.io.FileWriter;
import java.io.IOException;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import javax.swing.*;

public class UserInterfaceApp extends JFrame {

    private final JTextArea textArea = new JTextArea(8, 40);
    private final DateTimeFormatter dtFmt = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");

    // Pick ONE random green-ish hue for this run, reuse every time option 3 is selected.
    // Green is around 120° in HSV; allow a band [100°, 140°].
    private final float initialGreenHueDeg = 100f + (float) (Math.random() * 40f);
    private final float initialGreenHue = initialGreenHueDeg / 360f;

    public UserInterfaceApp() {
        super("Creating a User Interface I");
        setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);
        setLocationByPlatform(true);

        // Text box inside a scroll pane
        textArea.setLineWrap(true);
        textArea.setWrapStyleWord(true);
        JScrollPane scroll = new JScrollPane(textArea);
        scroll.setBorder(BorderFactory.createEmptyBorder(12, 12, 12, 12));
        setContentPane(scroll);

        // Menu bar with four items
        setJMenuBar(buildMenuBar());

        pack();
        setSize(560, 360);
        setLocationRelativeTo(null);
    }

    private JMenuBar buildMenuBar() {
        JMenuBar bar = new JMenuBar();
        JMenu menu = new JMenu("Menu");

        // 1) Print date/time to text box
        JMenuItem m1 = new JMenuItem(new AbstractAction("Print Date & Time") {
            @Override
            public void actionPerformed(ActionEvent e) {
                String now = LocalDateTime.now().format(dtFmt);
                textArea.append(now + System.lineSeparator());
            }
        });

        // 2) Write text box contents to log.txt (append)
        JMenuItem m2 = new JMenuItem(new AbstractAction("Write Text Box to log.txt") {
            @Override
            public void actionPerformed(ActionEvent e) {
                writeToLog(textArea.getText());
            }
        });

        // 3) Change frame background to the initial random GREEN hue (consistent per run).
        //    Label shows that same hue each time.
        final String greenLabel = "Set Background to Random Green (hue ≈ " + Math.round(initialGreenHueDeg) + "°)";
        final Color greenOncePerRun = Color.getHSBColor(initialGreenHue, 0.55f, 0.95f);

        JMenuItem m3 = new JMenuItem(new AbstractAction(greenLabel) {
            @Override
            public void actionPerformed(ActionEvent e) {
                getContentPane().setBackground(greenOncePerRun);
                // Keep the same label visible (not strictly necessary, but explicit)
                putValue(NAME, greenLabel);
                // small UX touch: keep text area readable
                textArea.setBackground(new Color(255, 255, 255, 230));
                textArea.repaint();
            }
        });

        // 4) Exit program
        JMenuItem m4 = new JMenuItem(new AbstractAction("Exit") {
            @Override
            public void actionPerformed(ActionEvent e) {
                System.exit(0);
            }
        });

        // Add items
        menu.add(m1);
        menu.add(m2);
        menu.add(m3);
        menu.addSeparator();
        menu.add(m4);

        bar.add(menu);
        return bar;
    }

    private void writeToLog(String contents) {
        // Writes to ./log.txt (working directory). Appends with a separator.
        String data = (contents == null) ? "" : contents;
        try (BufferedWriter bw = new BufferedWriter(new FileWriter("log.txt", true))) {
            bw.write("----- " + LocalDateTime.now().format(dtFmt) + " -----");
            bw.newLine();
            bw.write(data);
            if (!data.endsWith(System.lineSeparator())) {
                bw.newLine();
            }
            bw.flush();
            JOptionPane.showMessageDialog(this,
                    "Wrote text box contents to log.txt",
                    "Success",
                    JOptionPane.INFORMATION_MESSAGE);
        } catch (IOException ex) {
            JOptionPane.showMessageDialog(this,
                    "Failed to write to log.txt:\n" + ex.getMessage(),
                    "I/O Error",
                    JOptionPane.ERROR_MESSAGE);
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new UserInterfaceApp().setVisible(true));
    }
}



<img width="1638" height="957" alt="Screenshot 2025-08-11 at 1 31 14 AM" src="https://github.com/user-attachments/assets/4deb0088-b7d8-4a7b-bda8-881a37de9487" />
<img width="1638" height="957" alt="Screenshot 2025-08-11 at 1 31 06 AM" src="https://github.com/user-attachments/assets/bbd1f0f1-381e-4e90-bc6d-405a6b56092f" />
<img width="1638" height="957" alt="Screenshot 2025-08-11 at 1 30 54 AM" src="https://github.com/user-attachments/assets/364ad019-e3f6-433b-aa19-e9ebbbf6d203" />
<img width="562" height="358" alt="Screenshot 2025-08-11 at 1 30 23 AM" src="https://github.com/user-attachments/assets/2fab5ff5-ba51-4f26-84a6-8f9c996cc4d5" />
<img width="562" height="358" alt="Screenshot 2025-08-11 at 1 29 47 AM" src="https://github.com/user-attachments/assets/9c7cacc7-6127-4ea8-bd03-5caa3a9d986b" />
<img width="562" height="358" alt="Screenshot 2025-08-11 at 1 29 13 AM" src="https://github.com/user-attachments/assets/53f71c85-c850-49d8-9338-7e3e223a5ec2" />
