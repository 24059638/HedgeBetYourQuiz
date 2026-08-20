package com.mycompany.hedgeyourbetproject;
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class HedgeYourBet extends JFrame implements ActionListener {
    private String[] questions = {
        "Which state is known as the Golden State?",
        "Which state has the city of Miami?",
        "Which state is home to New York City?",
        "Disney World is located in which state?",
        "Hollywood is in which state?"
    };
    
    private int[] correctAnswers = {0, 1, 2, 1, 0};
    private String[] options = {"California", "Florida", "New York"};
    
    private int currentQuestion = 0;
    private int totalScore = 0;
    
    private JLabel questionLabel;
    private JCheckBox[] checkBoxes = new JCheckBox[3];
    private JButton submitButton;
    
    public HedgeYourBet() {
        setTitle("Hedge Your Bet Quiz");
        setSize(500, 300);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout(20, 20));
        
        questionLabel = new JLabel("", SwingConstants.CENTER);
        questionLabel.setFont(new Font("Arial", Font.BOLD, 16));
        add(questionLabel, BorderLayout.NORTH);
        
        JPanel checkPanel = new JPanel(new GridLayout(3, 1, 10, 10));
        for (int i = 0; i < 3; i++) {
            checkBoxes[i] = new JCheckBox(options[i]);
            checkBoxes[i].setFont(new Font("Arial", Font.PLAIN, 14));
            checkPanel.add(checkBoxes[i]);
        }
        add(checkPanel, BorderLayout.CENTER);
        
        submitButton = new JButton("Submit Answer");
        submitButton.setFont(new Font("Arial", Font.BOLD, 14));
        submitButton.addActionListener(this);
        add(submitButton, BorderLayout.SOUTH);
        
        showQuestion();
        setVisible(true);
    }
    
    private void showQuestion() {
        questionLabel.setText("Question " + (currentQuestion + 1) + " of 5: " + questions[currentQuestion]);
        for (JCheckBox box : checkBoxes) {
            box.setSelected(false);
        }
    }
    
    @Override
    public void actionPerformed(ActionEvent e) {
        int selectedCount = 0;
        for (JCheckBox box : checkBoxes) {
            if (box.isSelected()) selectedCount++;
        }
        
        if (selectedCount == 0) {
            JOptionPane.showMessageDialog(this, "Please select at least one answer!");
            return;
        }
        
        boolean isCorrect = checkBoxes[correctAnswers[currentQuestion]].isSelected();
        
        if (isCorrect) {
            if (selectedCount == 1) {
                totalScore += 5;
            } else if (selectedCount == 2) {
                totalScore += 2;
            } else {
                totalScore += 1;
            }
        }
        
        currentQuestion++;
        if (currentQuestion < 5) {
            showQuestion();
        } else {
            showResult();
        }
    }
    
    private void showResult() {
        String message;
        if (totalScore > 21) {
            message = "Fantastic!\nYour total score: " + totalScore + " / 25";
        } else if (totalScore > 15) {
            message = "Very good!\nYour total score: " + totalScore + " / 25";
        } else {
            message = "OK.\nYour total score: " + totalScore + " / 25";
        }
        
        JOptionPane.showMessageDialog(this, message);
        System.exit(0);
    }
    
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new HedgeYourBet());
    }
}
